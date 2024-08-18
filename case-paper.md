<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hospital Case Paper Form</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-8">
                <div class="card">
                    <div class="card-body">
                        <h1 class="card-title text-center mb-4">Hospital Case Paper</h1>
                        <form id="contactForm">
                            <div class="mb-3">
                                <label for="name" class="form-label">Patient Name:</label>
                                <input type="text" id="name" name="name" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="paperDate" class="form-label">Paper Date:</label>
                                <input type="date" id="paperDate" name="paperDate" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="dob" class="form-label">Date of Birth:</label>
                                <input type="date" id="dob" name="dob" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="gender" class="form-label">Gender:</label>
                                <select id="gender" name="gender" class="form-select" required>
                                    <option value="Male">Male</option>
                                    <option value="Female">Female</option>
                                    <option value="Other">Other</option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label for="bloodGroup" class="form-label">Blood Group:</label>
                                <input type="text" id="bloodGroup" name="bloodGroup" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="age" class="form-label">Age:</label>
                                <input type="number" id="age" name="age" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="mobile" class="form-label">Mobile Number:</label>
                                <input type="tel" id="mobile" name="mobile" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="address" class="form-label">Address:</label>
                                <input type="text" id="address" name="address" class="form-control" required>
                            </div>
                            <div class="mb-3">
                                <label for="message" class="form-label">Medical History/Notes:</label>
                                <textarea id="message" name="message" class="form-control" rows="4" required></textarea>
                            </div>
                            <div class="d-grid">
                                <button type="submit" class="btn btn-primary">Generate Case Paper</button>
                            </div>
                        </form>
                        <div id="responseMessage" class="mt-3"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Bootstrap JS Bundle -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <!-- jsPDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script>
        document.getElementById('contactForm').addEventListener('submit', function(event) {
            event.preventDefault(); // Prevent default form submission

            const name = document.getElementById('name').value;
            const paperDate = document.getElementById('paperDate').value;
            const dob = document.getElementById('dob').value;
            const gender = document.getElementById('gender').value;
            const bloodGroup = document.getElementById('bloodGroup').value;
            const age = document.getElementById('age').value;
            const mobile = document.getElementById('mobile').value;
            const address = document.getElementById('address').value;
            const message = document.getElementById('message').value;

            // Send data to the server
            fetch('/add_patient', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({ name, paperDate, dob, gender, bloodGroup, age, mobile, address, message })
            }).then(response => response.json())
              .then(data => {
                  if (data.success) {
                      // Generate PDF
                      const { jsPDF } = window.jspdf;
                      const doc = new jsPDF();

                      doc.setFont('helvetica', 'bold');
                      doc.setFontSize(16);
                      doc.text(20, 20, 'Hospital Name');
                      doc.setFontSize(12);
                      doc.text(20, 30, 'Address Line 1');
                      doc.text(20, 35, 'Address Line 2');
                      doc.text(20, 40, 'Phone: 123-456-7890');

                      doc.setFontSize(14);
                      doc.text(20, 50, 'SAVANTS\'S WELLNESS CENTER');

                      doc.setFont('helvetica', 'normal');
                      doc.setFontSize(12);

                      doc.text(20, 60, `Name: ${name}`);
                      doc.text(120, 60, `Date: ${paperDate}`);
                      doc.text(20, 70, `Date of Birth: ${dob}`);
                      doc.text(120, 70, `Gender: ${gender}`);
                      doc.text(20, 80, `Blood Group: ${bloodGroup}`);
                      doc.text(120, 80, `Age: ${age}`);
                      doc.text(20, 90, `Mobile: ${mobile}`);
                      doc.text(20, 100, `Address: ${address}`);

                      doc.setFontSize(14);
                      doc.text(20, 110, 'Medical History / Notes:');

                      doc.setFontSize(12);
                      const splitMessage = doc.splitTextToSize(message, 180);
                      doc.text(20, 120, splitMessage);

                      doc.save("hospital_case_paper.pdf");

                      document.getElementById('responseMessage').innerText = `Thank you, ${name}! Your case paper has been generated.`;
                  } else {
                      document.getElementById('responseMessage').innerText = 'Failed to add patient data.';
                  }
              });

            // Clear the form fields
            document.getElementById('contactForm').reset();
        });
    </script>
</body>
</html>
