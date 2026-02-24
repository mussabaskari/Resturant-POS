# POS Transaction System (C# WinForms)

A **Point of Sale (POS) desktop application** built using **C# Windows Forms** and **SQL Server**, designed to manage products, process sales, calculate totals, and generate printable invoices.  
This project demonstrates **Object-Oriented Programming**, **ADO.NET database integration**, and **event-driven UI design**.



## ✨ Features

- 🛒 Product management (Add / Update / Delete / View)  
- 🖼️ Product image upload and storage  
- 🧾 Shopping cart with quantity handling  
- 💰 Automatic subtotal, discount, tax, and final total calculation  
- 🖨️ Invoice / bill printing with preview  
- 🗃️ SQL Server database integration  
- ⚡ Real-time UI updates  
- 🧩 Modular design using UserControls  

---

## 🧠 Concepts & Technologies Used

### Programming & Framework
- C#
- Windows Forms (WinForms)
- Object-Oriented Programming (OOP)

### Database
- SQL Server / SQL Server Express
- ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataReader`)
- Parameterized Queries (SQL Injection prevention)

### UI Components
- DataGridView
- Buttons, Labels, TextBoxes
- PrintDocument & PrintPreviewDialog

---

## 🏗️ Application Structure
WindowsFormsApp5/

```

├── Form2.cs # Main application form
├── AddItemControl.cs # Product CRUD operations
├── ItemPanelControl.cs # Cart, totals & invoice printing
├── Database.sql # InventoryItems table
└── README.md
```

---

## 🗃️ Database Schema

### InventoryItems Table

| Column     | Type |
|-----------|------|
| Id        | INT (Primary Key) |
| ItemName | NVARCHAR |
| Price    | DECIMAL |
| ImageData| VARBINARY |

---

## ⚙️ How to Run the Project

### Requirements
- Windows 10 or later
- Visual Studio
- SQL Server / SQL Server Express
- .NET Framework (WinForms)

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/pos-transaction-system.git
   ```
2. Open the project in Visual Studio

3. Ensure SQL Server is running

4. Update the connection string if required:
```
Data Source=YOUR_SERVER_NAME;
Initial Catalog=product;
Integrated Security=True;
TrustServerCertificate=True;
```
5. Run the project:
```
Ctrl + F5
```

## 🧪 Usage Flow

- Add products using **Add Item Panel**
- Browse items on the main screen
- Click an item to add it to cart
- Increase quantity automatically
- Apply discount and tax
- Print invoice
- Data remains synchronized with database

---

## 🖨️ Invoice System

### Displays
- Product Name
- Price
- Quantity
- Total

### Calculates
- Subtotal
- Discount (%)
- Tax (%)
- Final Total

- Printable invoice with preview

---

## 🚧 Challenges Faced

- Database integration with WinForms
- Handling image storage as binary data
- Accurate cart and total calculations
- UI synchronization between controls
- Secure database operations

---

## ✅ Solutions

- Used parameterized SQL queries
- Modular UserControl-based architecture
- Centralized calculation logic
- Event-driven updates
- Input validation for prices and quantities

---

## 🚀 Future Enhancements

- User login and role management
- Sales reports and analytics
- Export invoices to PDF / Excel
- Entity Framework integration
- Migration to WPF or Web-based system

---

## 📜 License

This project is developed for **academic purposes only**.
