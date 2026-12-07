# Sales Order Management – ABAP Cloud (RAP)

A complete business app for the SAP BTP ABAP Environment, written in ABAP for Cloud Development
with the ABAP RESTful Application Programming Model (RAP):

- Sales orders with items, stored in your own database tables
- A Fiori Elements app (list + object page) generated from CDS annotations, no UI code
- Business logic: automatic order and item numbering, net amount calculation, order total,
  Confirm / Cancel actions, status-dependent buttons, and validations
- A demo data generator and an EML demo class that uses the business object from ABAP code

## Business rules built in

| Rule | Where |
|---|---|
| New orders get the next order number, today's date, currency INR (if empty) and status **Open** | `setInitialValues` |
| New items get the next item number (10, 20, 30…), the order's currency and unit EA (if empty) | `setItemDefaults` |
| Net amount = quantity × net price | `calculateNetAmount` |
| Order total = sum of item net amounts | CDS view `ZI_SO26_OrderTotal` |
| Customer name and sales organization are required | `validateCustomer` |
| Delivery date cannot be before the order date | `validateDates` |
| Quantity must be greater than zero | `validateQuantity` |
| **Confirm** only for open orders, **Cancel** for open and confirmed orders | `get_instance_features` |
| Cancelled orders cannot be edited; only open orders can be deleted | `get_instance_features` |

Status codes: `O` = Open, `C` = Confirmed, `X` = Cancelled.

## Before you start

1. Software component `ZABAP_CLOUD_2026` is created and cloned in **Manage Software Components**.
2. In Eclipse, refresh your H01 project (F5). Right-click the structure package `ZABAP_CLOUD_2026`
   → **New → ABAP Package**:
   - Name: `ZABAP_CLOUD_2026_SO`
   - Description: `Sales Order Management`
   - Superpackage: `ZABAP_CLOUD_2026` (package type Development)
   - Create a new transport request when asked. Use the same request for every object below.

Create every object below **inside `ZABAP_CLOUD_2026_SO`**. For each one, delete the template code Eclipse
generates, paste the whole file content, and press **Ctrl+S**. Activate with **Ctrl+F3**, or
**Ctrl+Shift+F3** to activate all inactive objects together.

## Step-by-step

| Step | File | How to create it in Eclipse (right-click the package → New → …) |
|---|---|---|
| 1 | `01_Table_ZSO26_HEAD` | Other ABAP Repository Object → Dictionary → **Database Table**, name `ZSO26_HEAD`. Activate. |
| 2 | `02_Table_ZSO26_ITEM` | **Database Table**, name `ZSO26_ITEM`. Activate. |
| 3 | `03_Class_ZCL_SO26_DATA_GENERATOR` | **ABAP Class**, name `ZCL_SO26_DATA_GENERATOR`. Activate, then press **F9** to run it. The console shows "6 sales orders and 18 items created." |
| 4 | `04_CDS_ZI_SO26_ORDERTOTAL` | Other → Core Data Services → **Data Definition**, name `ZI_SO26_ORDERTOTAL`. Activate. |
| 5 | `05_CDS_ZR_SO26_SALESORDER` | **Data Definition**, name `ZR_SO26_SALESORDER`. Save only (it refers to step 6). |
| 6 | `06_CDS_ZR_SO26_SALESORDERITEM` | **Data Definition**, name `ZR_SO26_SALESORDERITEM`. Save, then **Ctrl+Shift+F3** to activate steps 5 and 6 together. |
| 7 | `07_CDS_ZC_SO26_SALESORDER` | **Data Definition**, name `ZC_SO26_SALESORDER`. Save only. |
| 8 | `08_CDS_ZC_SO26_SALESORDERITEM` | **Data Definition**, name `ZC_SO26_SALESORDERITEM`. Save, then activate 7 and 8 together. |
| 9 | `09_MetadataExtension_ZC_SO26_SALESORDER` | Other → Core Data Services → **Metadata Extension**, name `ZC_SO26_SALESORDER`. Activate. |
| 10 | `10_MetadataExtension_ZC_SO26_SALESORDERITEM` | **Metadata Extension**, name `ZC_SO26_SALESORDERITEM`. Activate. |
| 11 | `11_BehaviorDefinition_ZR_SO26_SALESORDER` | Right-click data definition `ZR_SO26_SALESORDER` → **New Behavior Definition** (implementation type Managed). Replace the content and save. Don't activate yet. |
| 12 | `12_..._GlobalClass` + `13_..._LocalTypes` | In the behavior definition, put the cursor on `zbp_r_so26_salesorder` in line 1 → **Ctrl+1** → *Create behavior implementation class*. In the new class, open the **Local Types** tab at the bottom and replace its content with file 13. Global Class tab = file 12 (normally already correct). Save, then **Ctrl+Shift+F3** to activate the class and the behavior definition. |
| 13 | `14_BehaviorDefinition_ZC_SO26_SALESORDER` | Right-click data definition `ZC_SO26_SALESORDER` → **New Behavior Definition**. Replace the content and activate. |
| 14 | `15_ServiceDefinition_ZUI_SO26_SALESORDER` | Other → Business Services → **Service Definition**, name `ZUI_SO26_SALESORDER`. Activate. |
| 15 | *(wizard, no file)* | Right-click service definition `ZUI_SO26_SALESORDER` → **New Service Binding**: name `ZUI_SO26_SALESORDER_O4`, binding type **OData V4 – UI**. Activate, click **Publish**, then select entity `SalesOrder` and click **Preview**. |
| 16 | `16_Class_ZCL_SO26_EML_DEMO` | **ABAP Class**, name `ZCL_SO26_EML_DEMO`. Activate and press **F9**. It creates, reads and confirms an order from ABAP code. |

## Try it in the Fiori preview

- Click **Go** to see the 6 demo orders. Filter by order number, customer, sales org or status.
- Select an open order → **Confirm Order**. The button greys out for confirmed and cancelled orders.
- **Create** a new order: enter customer name and sales org, save, and see the order number,
  date and status filled in. Add items on the object page; item numbers and net amounts are calculated.
- Try a delivery date before the order date, or quantity 0, to see the validations.
- The order total is calculated from saved items; refresh the page after changing items.

## Push it to GitHub

You don't copy these files into the GitHub repository yourself. The ABAP system owns the
repository and writes the objects there in its own format:

1. In Eclipse, open the **Transport Organizer** view.
2. Release the task, then the transport request that holds these objects.
3. The system pushes the objects to `ABAP_CLOUD_2026` on GitHub. Check the commit history there.

## If something doesn't activate

- **`I_CurrencyStdVH` not found** (step 7): delete the `@Consumption.valueHelpDefinition` line above
  `CurrencyCode`. It only adds the currency value help.
- **Object refers to something that doesn't exist yet**: follow the step order. Steps 5+6 and
  7+8 must be activated together.
- **Behavior class methods missing**: make sure the whole Local Types content was replaced, not appended.
