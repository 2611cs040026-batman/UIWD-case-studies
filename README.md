# UIWD-case-studies 1
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Helpdesk & Circular Portal</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: Arial, sans-serif; color: #243047; background: #f3f6fb; }
    header { background: #173b70; color: white; padding: 24px 8%; }
    header h1 { margin: 0 0 8px; }
    nav { background: #102b50; padding: 12px 8%; }
    nav a { color: white; margin-right: 20px; text-decoration: none; }
    main { max-width: 1100px; margin: 25px auto; padding: 0 18px; }
    .notice-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 16px; }
    .card, .panel { background: white; padding: 18px; border-radius: 10px; box-shadow: 0 2px 8px #0001; }
    .card h3 { color: #173b70; margin-top: 0; }
    a { color: #1457a6; }
    form { display: grid; gap: 12px; }
    input, select, textarea, button { width: 100%; padding: 10px; font: inherit; }
    button { background: #173b70; color: white; border: 0; border-radius: 6px; cursor: pointer; }
    footer { text-align: center; padding: 20px; background: #e3eaf4; margin-top: 30px; }
    @media (max-width: 600px) { nav a { display: inline-block; margin: 5px 12px 5px 0; } }
  </style>
</head>
<body>
  <header>
    <h1>Student Helpdesk & Circular Portal</h1>
    <p>Malla Reddy University – Student Information Centre</p>
  </header>
  <nav>
    <a href="#notices">Latest Notices</a>
    <a href="#downloads">Downloads</a>
    <a href="#helpdesk">Helpdesk</a>
  </nav>
  <main>
    <section id="notices">
      <h2>Latest Notices</h2>
      <div class="notice-grid">
        <article class="card"><h3>Academic Circular</h3><p>Check the department notice board for academic updates.</p><small>Sample notice</small></article>
        <article class="card"><h3>Examination Update</h3><p>Examination schedules will be shared here when published.</p><small>Sample notice</small></article>
        <article class="card"><h3>Campus Announcement</h3><p>Find information about university events and activities.</p><small>Sample notice</small></article>
      </div>
    </section>
    <section id="downloads" class="panel" style="margin-top:20px">
      <h2>Important Links & Downloads</h2>
      <ul>
        <li><a href="https://www.mru.edu.in/" target="_blank" rel="noopener">University Website</a></li>
        <li><a href="#helpdesk">Student Enquiry Form</a></li>
      </ul>
      <p>Upload official circular files to your project and replace this text with their download links.</p>
    </section>
    <section id="helpdesk" class="panel" style="margin-top:20px">
      <h2>Student Enquiry</h2>
      <form id="enquiryForm">
        <label>Student name <input name="name" required></label>
        <label>Roll number <input name="roll" required></label>
        <label>Email <input type="email" name="email" required></label>
        <label>Enquiry category
          <select name="category" required>
            <option value="">Select category</option><option>Academics</option><option>Examinations</option><option>Transport</option><option>Other</option>
          </select>
        </label>
        <label>Message <textarea name="message" rows="4" required></textarea></label>
        <button type="submit">Submit Enquiry</button>
      </form>
      <p id="result" role="status"></p>
    </section>
  </main>
  <footer>Student Helpdesk Portal – Demonstration webpage</footer>
  <script>
    document.getElementById("enquiryForm").addEventListener("submit", function(event) {
      event.preventDefault();
      const studentName = this.elements.name.value.trim();
      document.getElementById("result").textContent =
        "Thank you, " + studentName + ". Your sample enquiry has been recorded on this page.";
      this.reset();
    });
  </script>
</body>
</html>

 
