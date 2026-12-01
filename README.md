# Inventory Fixer

Inventory Fixer reads `filteredResponse.json` from the [InFlow → WebDAV Inventory Sync](https://github.com/ehansontamu/inflow-to-webdav-inventory) and updates BigCommerce inventory for closeout SKUs. It also disables purchasing and inventory tracking for products assigned to discontinued categories.

## How it updates BigCommerce

1. **Discontinued products.** If a row has a SKU and `BigCommerceCategoryIds` includes `49`, `50`, `51`, or `52`, the script looks up the BigCommerce product by SKU, sets availability to `disabled`, and sets inventory tracking to `none`. Discontinued status takes precedence over closeout, including when another SKU belongs to the same product.
2. **Closeout SKUs.** For remaining rows with a SKU and `Closeout` set to `Y` (case-insensitive), the script calculates the quantity below. Missing or invalid quantity values count as zero.
3. **Tracking and adjustment.** The script uses variant tracking and variant IDs for products with multiple variants. For single-variant products, it uses product tracking and the SKU. It submits the calculated quantities as absolute adjustments for the configured BigCommerce location.

```text
quantity = max(0, Qty - bc_status9 - bc_status7 + quantityOnPurchaseOrder)
```

`Qty` is available inFlow inventory. `bc_status9` and `bc_status7` are order quantities for AggieBuy Approval and Awaiting Verification, respectively. `quantityOnPurchaseOrder` is the incoming inFlow quantity.

## Schedule and manual runs

The [Inventory Fixer workflow](.github/workflows/inventory_fixer.yml) listens for `workflow_dispatch` and runs [inventory_fixer.py](inventory_fixer.py) once on a GitHub-hosted runner. It has a 10-minute job timeout and lets an active run finish before another starts.

The scheduled runs appear to come from the `inventory-fixer-dispatcher` Cloudflare Worker. The saved Worker code checks for queued or active runs before calling GitHub's workflow dispatch API. The schedule matches the December 1, 2026 [run history](https://github.com/ehansontamu/inventory_fixer/actions/workflows/inventory_fixer.yml).

| Central time | Dispatch cadence |
| --- | --- |
| 6:00 a.m. through 6:59 p.m. | Every 10 minutes |
| 7:00 p.m. through 5:59 a.m. | On the hour and half hour |

To start a run manually, open [Inventory Fixer in GitHub Actions](https://github.com/ehansontamu/inventory_fixer/actions/workflows/inventory_fixer.yml), select **Run workflow**, and choose the branch. Scheduled, manual, and local runs all write to the configured BigCommerce store.

## Configuration

Set repository secrets for GitHub Actions or shell environment variables for a local run.

| Variable | Purpose | Local default when omitted |
| --- | --- | --- |
| `FILTERED_JSON_URL` | URL of the published `filteredResponse.json` | Required |
| `BC_STORE_ID` | BigCommerce store identifier | Required |
| `BC_AUTH_TOKEN` | BigCommerce API token with catalog read and write access and inventory write access | Required |
| `BC_BASE_URL` | BigCommerce API base URL | `https://api.bigcommerce.com/stores` |
| `BC_LOCATION_ID` | Numeric BigCommerce inventory location ID | `1` |
| `ADJUSTMENT_REASON` | Reason sent with the inventory adjustment | `Closeout inventory sync` |

Set all six secrets for GitHub Actions. The workflow passes unset secrets as empty strings, which bypasses the script's local defaults. In particular, an empty `BC_LOCATION_ID` causes startup to fail.

## Run locally

Use Python 3.10, the version used by the workflow. From the repository root, configure the environment variables above and run

```sh
python -m pip install -r requirements.txt
python inventory_fixer.py
```

To run the existing unit tests, use `python -m unittest test_inventory_fixer`.

## Output and troubleshooting

The script writes two inspection files beside `inventory_fixer.py`.

| File | What to check |
| --- | --- |
| `to_push_inventory.json` | The absolute adjustment payload prepared for BigCommerce |
| `to_toggle_tracking.json` | Product-level tracking and availability operations, including lookup and update failures |

Open the **Run inventory fixer** step in GitHub Actions and check for feed, SKU lookup, tracking, or adjustment errors. The script logs some failures without failing the job, so check for the adjustment success message when there are quantities to send. If the script cannot load a nonempty JSON array, it writes empty inspection files and skips BigCommerce updates.
