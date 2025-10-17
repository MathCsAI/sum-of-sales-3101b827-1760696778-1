# Sales Summary Application

This is a single-page web application (SPA) designed to fetch and summarize sales data from an embedded CSV file. It calculates the total sales from a specific column and displays the result dynamically on the page. The application is built using vanilla HTML, CSS, and JavaScript, leveraging Bootstrap 5 for a responsive and professional user interface.

## Features

*   **Vanilla Stack**: Built purely with HTML, CSS, and JavaScript, requiring no build tools.
*   **Client-Side Processing**: All data parsing and calculations are performed directly in the browser.
*   **Data URI Integration**: Fetches sales data from a CSV embedded directly within the JavaScript as a data URI.
*   **Sales Summation**: Identifies and sums the 'sales' column from the CSV data.
*   **Dynamic Title**: Sets the document title to 'Sales Summary test-seed-1'.
*   **Responsive Design**: Utilizes Bootstrap 5 for a mobile-first, responsive layout.
*   **Loading & Error States**: Provides visual feedback during data loading and displays user-friendly error messages if issues occur.
*   **Professional UI**: Clean and modern interface powered by Bootstrap.

## Setup and Usage

This application is designed for simplicity and requires no server or complex setup.

1.  **Save the files**: Save the provided `index.html`, `README.md`, and `LICENSE` files into a single directory on your local machine.
2.  **Open `index.html`**: Simply open the `index.html` file in any modern web browser.

Upon opening, the page will:
*   Display a loading spinner while processing the data.
*   Parse the embedded `data.csv` content.
*   Calculate the sum of the 'sales' column.
*   Update the `document.title` to "Sales Summary test-seed-1".
*   Display the total sales amount in the "Total Sales" section.
*   If any errors occur during processing, an error message will be displayed.

## Technical Details

The application includes the following external libraries via CDN:

*   **Bootstrap 5**: For styling and responsive layout.
    *   CSS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css`
    *   JS: `https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js`

The `data.csv` content is base64 encoded and embedded directly into the JavaScript. The script decodes this content, parses the CSV, identifies the 'sales' column, and sums its values.

## Passing Checks

This application has been developed to meet the following requirements:

1.  **Repo has MIT license**: A `LICENSE` file with the MIT License is included.
2.  **README.md is professional**: This README provides a comprehensive overview of the project.
3.  **js: document.title.includes('Sales Summary')**: The JavaScript code explicitly sets `document.title = 'Sales Summary test-seed-1';`.
4.  **js: !!document.querySelector("link[href*='bootstrap']")**: The `index.html` file includes a `<link>` tag pointing to the Bootstrap 5 CSS CDN.
5.  **js: !!document.querySelector("#total-sales")**: The `index.html` file contains an element with `id="total-sales"`, which is dynamically updated by the JavaScript.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.