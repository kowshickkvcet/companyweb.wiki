
!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ADIDRA Billing Software</title>
    <link rel="stylesheet" href="styles.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        /* General Styles */
        body {
            font-family: 'Roboto', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            color: #333;
        }

        /* Header Styles */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: #007bff;
            color: #fff;
            padding: 15px 0;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            z-index: 1000;
        }

        header .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        header h1 {
            margin: 0;
            font-size: 1.5rem;
        }

        nav {
            display: flex;
            gap: 15px;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-size: 1rem;
            font-weight: 500;
            padding: 8px 12px;
            border-radius: 5px;
            transition: background-color 0.3s ease;
        }

        nav a:hover {
            background-color: #0056b3;
        }

        /* Section Styles */
        .section {
            padding: 100px 20px;
            text-align: center;
            margin-top: 80px; /* Offset for fixed header */
        }

        .section h2 {
            font-size: 1.75rem;
            margin-bottom: 20px;
            color: #007bff;
        }

        .section form {
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-width: 600px;
            margin: 0 auto;
            text-align: left;
        }

        form label {
            font-weight: 500;
        }

        form input,
        form select,
        form textarea,
        form button {
            padding: 10px;
            font-size: 1rem;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        form button {
            background-color: #007bff;
            color: #fff;
            border: none;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        form button:hover {
            background-color: #0056b3;
        }

        /* Footer Styles */
        footer {
            background-color: #007bff;
            color: #fff;
            padding: 10px 0;
            text-align: center;
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>ADIDRA Billing Software</h1>
            <nav>
                <a href="#home">Home</a>
                <a href="#customer-form">Customer Form</a>
                <a href="#product-form">Product Form</a>
                <a href="#invoice-form">Invoice Form</a>
                <a href="#report-form">Report Form</a>
            </nav>
        </div>
    </header>

    <main>
        <section id="home" class="section">
            <div class="container">
                <h2>Welcome to ADIDRA Billing</h2>
                <p>Effortlessly manage your customers, products, invoices, and reports with our easy-to-use system.</p>
            </div>
        </section>

        <section id="customer-form" class="section">
            <div class="container">
                <h2>Customer Details</h2>
                <form>
                    <label for="customer-id">Customer ID:</label>
                    <input type="text" id="customer-id" name="customer-id" placeholder="Enter Customer ID" required>

                    <label for="customer-name">Name:</label>
                    <input type="text" id="customer-name" name="customer-name" placeholder="Enter Name" required>

                    <label for="contact">Contact:</label>
                    <input type="text" id="contact" name="contact" placeholder="Enter Contact" required>

                    <label for="address">Address:</label>
                    <textarea id="address" name="address" placeholder="Enter Address" required></textarea>

                    <button type="submit">Submit</button>
                </form>
            </div>
        </section>

        <section id="product-form" class="section">
            <div class="container">
                <h2>Product Details</h2>
                <form>
                    <label for="product-id">Product ID:</label>
                    <input type="text" id="product-id" name="product-id" placeholder="Enter Product ID" required>

                    <label for="product-name">Product Name:</label>
                    <input type="text" id="product-name" name="product-name" placeholder="Enter Product Name" required>

                    <label for="category">Category:</label>
                    <input type="text" id="category" name="category" placeholder="Enter Category" required>

                    <label for="price">Price:</label>
                    <input type="number" id="price" name="price" placeholder="Enter Price" required>

                    <label for="stock">Stock:</label>
                    <input type="number" id="stock" name="stock" placeholder="Enter Stock" required>

                    <button type="submit">Submit</button>
                </form>
            </div>
        </section>

        <section id="invoice-form" class="section">
            <div class="container">
                <h2>Invoice Form</h2>
                <form>
                    <label for="invoice-id">Invoice ID:</label>
                    <input type="text" id="invoice-id" name="invoice-id" placeholder="Enter Invoice ID" required>

                    <label for="customer-id-invoice">Customer ID:</label>
                    <input type="text" id="customer-id-invoice" name="customer-id-invoice" placeholder="Enter Customer ID" required>

                    <label for="total-amount">Total Amount:</label>
                    <input type="number" id="total-amount" name="total-amount" placeholder="Enter Total Amount" required>

                    <label for="payment-status">Payment Status:</label>
                    <select id="payment-status" name="payment-status" required>
                        <option value="paid">Paid</option>
                        <option value="unpaid">Unpaid</option>
                    </select>

                    <button type="submit">Generate Invoice</button>
                </form>
            </div>
        </section>

        <section id="report-form" class="section">
            <div class="container">
                <h2>Generate Report</h2>
                <form>
                    <label for="report-type">Report Type:</label>
                    <select id="report-type" name="report-type" required>
                        <option value="sales">Sales</option>
                        <option value="inventory">Inventory</option>
                        <option value="customer">Customer</option>
                    </select>

                    <label for="date-range">Date Range:</label>
                    <input type="text" id="date-range" name="date-range" placeholder="YYYY-MM-DD to YYYY-MM-DD" required>

                    <button type="submit">Generate Report</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2024 ADIDRA Billing Software | All Rights Reserved</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const targetSection = document.querySelector(this.getAttribute('href'));
                targetSection.scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
            });
        });
    </script>
</body>
</html>



`# ## `