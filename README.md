# 🧾 Invoice to Excel

A Power Automate flow that reads an invoice, extracts the key details with AI Builder, and adds them as a new row in an Excel table. No more manual data entry.

## 🔄 How It Works

Manual trigger → Process invoices (AI Builder) → Add a row into a table (Excel)

1. **Manually trigger a flow**: Start the flow on demand and provide an invoice file.
2. **Process invoices**: The AI Builder invoice model reads the file and returns the invoice details.
3. **Add a row into a table**: The details are saved as a new row in `InvoiceTable`.

## 🗂️ Field Mapping

| Excel Column   | AI Builder Output      |
|----------------|------------------------|
| Invoice Number | Invoice ID             |
| Invoice Date   | Invoice date (text)    |
| Due Date       | Due date (text)        |
| Supplier       | Vendor name            |
| Total          | Invoice total (number) |

## ✅ Requirements

- Microsoft 365 account with Power Automate
- AI Builder credits in your environment
- An Excel workbook named `Invoice_Processing.xlsx` in OneDrive or SharePoint
- A table named `InvoiceTable` with these headers: Invoice Number, Invoice Date, Due Date, Supplier, Total

## 🛠️ Setup

1. Create `Invoice_Processing.xlsx` and add the five headers above.
![OneDrive](img/onedrive.png)
2. Select the headers and turn them into a table (Insert > Table), then name it `InvoiceTable`.
3. In Power Automate, create an instant cloud flow with a manual trigger.
![Manually trigger a flow](img/ManuallyTriggerAFlow.png)
4. Add the **Process invoices** action (AI Builder).
![AI Builder Process Invoice](img/AI%20Builder_ProcessInvoice.png)
6. Add **Excel (One Drive) > Add a row into a table**, choose the file and table, and map the fields using the table above.
![Add a row into a table](img/AddARowIntoATable.png)
7. Save, then select **Test** to run it with a sample invoice.
![Test the flow](img/Test.png)

## ▶️ Usage

1. Open the flow in Power Automate and select **Run**.
2. Provide an invoice file.
3. Open `Invoice_Processing.xlsx` to see the new row.
![Excel result](img/Excel.png)
## 🩺 Troubleshooting

- **Table not found:** Make sure the range is formatted as a table named `InvoiceTable`.
- **Empty or wrong values:** Try a clearer PDF or image file.
- **Credits error:** Your environment needs AI Builder capacity.

## 🚀 Future Improvements

- Process multiple invoices in one run with an Apply to each loop
- Trigger automatically when a file or email arrives
- Add a review step for low confidence results
- Capture more fields such as tax, currency and line items

## 🧰 Tech Stack

Power Automate, AI Builder, Excel , OneDrive or SharePoint

