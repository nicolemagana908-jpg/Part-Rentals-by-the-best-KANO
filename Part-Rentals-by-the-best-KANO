<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Party Planners - By The Best "Kano"</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

  <style>
    /* Reset */
    * { box-sizing: border-box; }
    body {
      font-family: 'Poppins', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #fff9f9;
      color: #333;
      margin: 0; padding: 0;
      line-height: 1.6;
      min-height: 100vh;
      display: flex; flex-direction: column; align-items: center;
    }

    /* Back Button */
    .back-btn {
      position: fixed; top: 1rem; left: 1rem;
      background: #d81b60; color: white;
      padding: 0.5rem 1rem; border-radius: 8px;
      text-decoration: none; font-weight: 600;
      font-size: 1rem;
      box-shadow: 0 4px 10px rgba(216, 27, 96, 0.3);
      transition: background-color 0.3s ease, transform 0.2s ease;
      z-index: 1000;
    }
    .back-btn:hover { background: #b0003a; transform: scale(1.05); }

    header {
      background-color: #ffe6f0;
      text-align: center; padding: 2.5rem 1rem;
      box-shadow: 0 4px 8px rgba(216, 27, 96, 0.15);
      width: 100%; max-width: 1000px;
    }
    header img {
      width: 180px; max-width: 80vw;
      border-radius: 12px; box-shadow: 0 4px 10px rgba(216, 27, 96, 0.4);
      margin-bottom: 1rem;
    }
    header h1 {
      font-size: 2.8rem; color: #e91e63;
      margin: 0 0 0.25rem 0; letter-spacing: 1.5px;
      font-family: 'Pacifico', cursive;
    }
    header p {
      font-size: 1.25rem; font-weight: 600;
      color: #ad1457; margin: 0;
    }

    nav {
      width: 100%; max-width: 1000px;
      background: #ffd6e0; display: flex;
      justify-content: center; gap: 1rem;
      padding: 0.8rem 0;
      box-shadow: 0 2px 6px rgba(216,27,96,0.15);
    }
    nav a {
      color: #d81b60; font-weight: 600;
      text-decoration: none; transition: color 0.3s ease;
    }
    nav a:hover { color: #b0003a; }

    main { flex: 1; max-width: 1000px; margin: 2rem 1rem 3rem 1rem; padding: 0 1rem; width: 100%; }

    section {
      background: #fff;
      margin-bottom: 2.5rem; padding: 2rem 2rem 2.5rem 2rem;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgb(216 27 96 / 0.15);
    }
    section h2 {
      color: #d81b60; font-size: 2rem;
      margin-top: 0; margin-bottom: 1rem;
      border-bottom: 3px solid #e91e63; padding-bottom: 0.3rem;
      letter-spacing: 1px; font-family: 'Pacifico', cursive;
    }
    h3 { font-family: 'Pacifico', cursive; }

    /* About */
    .contact p { margin: 0.3rem 0; font-size: 1.1rem; }
    .contact a { color: #d81b60; font-weight: 600; text-decoration: none; transition: color 0.3s ease; }
    .contact a:hover, a:hover { color: #b0003a; text-decoration: underline; }

    /* Equipment List */
    ul { list-style-type: disc; padding-left: 1.4rem; margin-top: 0; }
    ul li { margin-bottom: 0.6rem; font-size: 1.1rem; }

    /* Equipment & Event images */
    .equipment-gallery img,
    .event-gallery img { width: 100%; max-width: 300px; margin: 0.7rem 1rem 1rem 0; border-radius: 10px; box-shadow: 0 6px 15px rgb(216 27 96 / 0.25); transition: transform 0.3s ease; cursor: pointer; }
    .equipment-gallery img:hover,
    .event-gallery img:hover { transform: scale(1.05); }

    .equipment-gallery, .event-gallery { display: flex; flex-wrap: wrap; gap: 1rem; justify-content: start; }

    /* Testimonials */
    blockquote {
      background: #ffe6f0; border-left: 6px solid #d81b60;
      padding: 1rem 1.5rem; margin: 1.5rem 0; font-style: italic;
      color: #6a1b4d; border-radius: 8px; box-shadow: 0 2px 6px rgb(216 27 96 / 0.15);
    }

    /* Rental Agreement Link */
    .agreement-link {
      font-weight: 700; display: inline-block; background-color: #d81b60; color: white;
      padding: 0.6rem 1.2rem; border-radius: 8px; text-decoration: none; transition: background-color 0.3s ease; margin-top: 0.8rem;
    }
    .agreement-link:hover { background-color: #b0003a; }

    /* Footer */
    footer {
      background-color: #ffe6f0; text-align: center;
      padding: 1.5rem 1rem; font-size: 0.95rem;
      color: #9c3353; box-shadow: inset 0 4px 10px rgb(216 27 96 / 0.15);
      user-select: none; width: 100%; max-width: 1000px;
    }

    /* Responsive */
    @media (max-width: 600px) {
      .equipment-gallery img, .event-gallery img { max-width: 100%; margin: 0.7rem 0; }
      .equipment-gallery, .event-gallery { justify-content: center; }
    }

    /* Rental Agreement Form */
    #rental-form-section { background: #fff; border-radius: 12px; padding: 2rem; box-shadow: 0 4px 12px rgb(216 27 96 / 0.15); margin-bottom: 3rem; }
    #rental-form-section h2 { color: #d81b60; text-align: center; margin-bottom: 1.5rem; border-bottom: 3px solid #e91e63; padding-bottom: 0.3rem; letter-spacing: 1px; font-family: 'Pacifico', cursive; }
    form { max-width: 600px; margin: 0 auto; }
    label { display: block; margin-top: 1rem; font-weight: 600; color: #ad1457; }
    input[type="text"], input[type="email"], input[type="date"], textarea {
      width: 100%; padding: 0.6rem; margin-top: 0.3rem; border-radius: 6px; border: 1px solid #ccc; font-size: 1rem; font-family: inherit; box-sizing: border-box;
    }
    textarea { resize: vertical; min-height: 100px; }
    button {
      margin-top: 2rem; background-color: #d81b60; color: white; border: none;
      padding: 0.8rem 1.8rem; font-size: 1.1rem; font-weight: 700; border-radius: 8px;
      cursor: pointer; transition: background-color 0.3s ease; display: block; width: 100%; max-width: 300px; margin-left: auto; margin-right: auto;
    }
    button:hover { background-color: #b0003a; }
    .note { font-size: 0.9rem; margin-top: 0.4rem; color: #555; }
    label input[type="checkbox"] { margin-right: 0.5rem; vertical-align: middle; transform: scale(1.1); }
    label a { color: #d81b60; font-weight: 600; text-decoration: none; }
    label a:hover { color: #b0003a; text-decoration: underline; }
  </style>
</head>
<body>

  <!-- Back Button -->
  <a href="javascript:history.back()" class="back-btn">← Back</a>

  <header>
    <img src="https://images.squarespace-cdn.com/content/v1/5f96faaa44ad17720f981ae1/a4d3cb5a-c374-4730-8e78-d42e579f8568/TORI+ARTIS+THE+PLANNER+PARTY+SUMMIT+EVENT.png?format=2500w" alt="Party Planners Logo">
    <h1>Party Planners</h1>
    <p>By The Best "Kano"</p>
  </header>

  <main>
    <!-- About Us -->
    <section id="about-us">
      <h2>About Us</h2>
      <p>We are a premier party equipment rental service based in Kano. Our vision is to become the guiding rental company that utilizes technology to provide customers with quick, reliable, and convenient access to rental services—anytime, anywhere.</p>
      <div class="contact">
        <p>Email: <a href="mailto:contact@partyplannerskano.com">contact@partyplannerskano.com</a></p>
        <p>Phone: +234-803-123-4567</p>
        <p>Address: 123 Event Street, Kano, Nigeria</p>
      </div>
    </section>

    <!-- Equipment -->
    <section id="equipment">
      <h2>Equipment for Rental</h2>
      <div class="equipment-gallery">
        <figure>
          <img src="https://tse2.mm.bing.net/th/id/OIP.RbI4xf2G8d-UaJw0KB_NpQHaGv?rs=1&pid=ImgDetMain&o=7&rm=3" alt="Popcorn Machine">
          <figcaption>Popcorn Machines (PPX-200)</figcaption>
        </figure>
        <figure>
          <img src="https://cdn.itsoverflowing.com/wp-content/uploads/2025/03/Immersive-Pink-Sound-System-Setup.jpg" alt="Sound System">
          <figcaption>Sound Systems (Yamaha XP-Series)</figcaption>
        </figure>
        <figure>
          <img src="https://i.pinimg.com/originals/8e/f0/c2/8ef0c240c612720b9aa7f53542b30ac8.jpg" alt="Lighting Kit">
          <figcaption>Lighting Kits (SmartLED LX100)</figcaption>
        </figure>
        <figure>
          <img src="https://i.pinimg.com/originals/ff/8c/de/ff8cde3a02d1c124b27a43430f0ff116.jpg" alt="Canopy Tent">
          <figcaption>Canopy Tents – Multiple Sizes</figcaption>
        </figure>
        <figure>
          <img src="https://i.pinimg.com/736x/fc/24/ab/fc24abeb40034c6c42b7f0fef33ccb77--kids-table-and-chairs-kid-table.jpg" alt="
          Chairs and Tables">
          <figcaption>Chairs & Tables – Foldable and banquet-style</figcaption>
        </figure>
        <figure>
          <img src="https://tse1.mm.bing.net/th/id/OIP.viYOOxIAd7XN54142d9w8gHaHa?rs=1&pid=ImgDetMain&o=7&rm=3" alt="Bouncy Castle">
          <figcaption>Bouncy Castles – Fun for all ages!</figcaption>
        </figure>
      </div>

      <h3>Current Promotions</h3>
      <ul>
        <li>10% Off All Weekend Rentals!</li>
        <li>New: Digital Photo Booths (Model: Snap360 Pro)</li>
      </ul>

      <h3>Care & Maintenance Tips</h3>
      <ul>
        <li>Keep equipment dry and covered when not in use.</li>
        <li>Supervise children around powered devices.</li>
        <li>Return items clean and properly packed.</li>
      </ul>
    </section>

    <!-- Past Events -->
    <section id="past-events">
      <h2>Past Events</h2>
      <div class="event-gallery">
        <img src="https://i.pinimg.com/originals/5f/a4/59/5fa4595026157a43f3323ebd5e03de45.jpg" alt="Event Photo 1">
        <img src="https://tse3.mm.bing.net/th/id/OIP.k1ndJ6yVasmzlHIDBfcfuwHaHa?rs=1&pid=ImgDetMain&o=7&rm=3" alt="Event Photo 2">
      </div>
      <blockquote>
        “Party Planners made our daughter’s birthday magical! Everything was seamless.”<br>— Fatima S., Kano
      </blockquote>
      <blockquote>
        “The sound system was amazing. Will definitely book again.”<br>— Musa T., Abuja
      </blockquote>
    </section>

    <!-- Rental Agreement -->
    <section id="rental-agreement">
      <h2>Rental Agreement</h2>
      <p>Please read our full terms before booking:</p>
      <div class="agreement-box">
        <strong>Party Planners Equipment Rental Agreement</strong><br><br>
        1. <strong>Parties:</strong> This Agreement is between Party Planners Kano (“Company”) and the Renter (“Customer”) named in the Rental Agreement Form.<br><br>
        2. <strong>Equipment:</strong> The Company agrees to rent the equipment listed in the Rental Agreement Form to the Customer for the dates specified. The Customer shall inspect the equipment upon receipt and notify the Company of any damage.<br><br>
        3. <strong>Rental Period:</strong> Starts on Rental Start Date and ends on Rental End Date. Late returns may incur additional charges.<br><br>
        4. <strong>Payment:</strong> Customer agrees to pay the total rental fee. Payments are non-refundable unless Company cancels.<br><br>
        5. <strong>Use of Equipment:</strong> Equipment must be used safely and for intended purposes only. Customer is responsible for any damage.<br><br>
        6. <strong>Security Deposit:</strong> Some equipment may require a deposit. Refundable if equipment is returned in good condition.<br><br>
        7. <strong>Liability:</strong> Company is not responsible for injuries or damages during rental period. Customer assumes responsibility.<br><br>
        8. <strong>Maintenance & Care:</strong> Customer must follow care instructions. Equipment must be returned clean and functional.<br><br>
        9. <strong>Cancellation Policy:</strong> Cancellations 48+ hours before rental may get partial refund. Within 48 hours, fee may be forfeited.<br><br>
        10. <strong>Governing Law:</strong> This Agreement is governed by the laws of Nigeria.<br><br>
        By submitting the rental request, Customer agrees to all terms above.
      </div>
      <p style="margin-top: 1rem;">
        Or <a href="#rental-form-section" style="color:#d81b60; font-weight:600; text-decoration: underline;">fill out the Rental Agreement Form below</a> to submit your rental request.
      </p>
    </section>

    <!-- Rental Form -->
    <section id="rental-form-section">
      <h2>Rental Agreement Form</h2>
      <form action="https://formspree.io/f/your-form-id" method="POST">

        <label for="fullName">Full Name *</label>
        <input type="text" id="fullName" name="fullName" required placeholder="Your full name" />

        <label for="email">Email Address *</label>
        <input type="email" id="email" name="_replyto" required placeholder="you@example.com" />

        <label for="phone">Phone Number *</label>
        <input type="text" id="phone" name="phone" required placeholder="+234-XXX-XXX-XXXX" />

        <label for="equipment">Equipment to Rent *</label>
        <textarea id="equipment" name="equipment" required placeholder="List the equipment you want to rent"></textarea>

        <label for="rentalStart">Rental Start Date *</label>
        <input type="date" id="rentalStart" name="rentalStart" required />

        <label for="rentalEnd">Rental End Date *</label>
        <input type="date" id="rentalEnd" name="rentalEnd" required />

        <label for="comments">Additional Comments</label>
        <textarea id="comments" name="comments" placeholder="Any special requests or notes"></textarea>

        <label>
          <input type="checkbox" name="agreement" required />
          I have read and agree to the <a href="#rental-agreement">Rental Agreement Terms</a>.
        </label>

        <button type="submit">Submit Rental Request</button>
      </form>
    </section>
  </main>

  <footer>
    &copy; 2025 Party Planners - By The Best "Kano". All rights reserved.
  </footer>

</body>
</html>
