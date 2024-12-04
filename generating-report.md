<script>
    document.querySelector('#report-form button').addEventListener('click', (e) => {
        e.preventDefault();
        fetch('/generate-report')
            .then(response => response.json())
            .then(data => {
                let reportHTML = '<h2>Generated Report</h2><table>';
                reportHTML += '<tr><th>ID</th><th>Name</th><th>Contact</th><th>Address</th></tr>';
                data.forEach(row => {
                    reportHTML += `<tr><td>${row.customer_id}</td><td>${row.name}</td><td>${row.contact}</td><td>${row.address}</td></tr>`;
                });
                reportHTML += '</table>';
                document.querySelector('#report-form .container').innerHTML = reportHTML;
            })
            .catch(err => console.error(err));
    });
</script>