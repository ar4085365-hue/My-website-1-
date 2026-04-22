'''html
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anshul Palace and Restaurant</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 0; background-image: linear-gradient(to right, red, orange, yellow, green, blue, indigo, violet): #f8f9fa; text-align: center; color: #333; }
        header { background: #1a252f; color: white; padding: 30px 20px; }
        
        /* Photo Gallery Style */
        .photo-gallery { display: flex; overflow-x: auto; gap: 10px; padding: 20px; background: #fff; }
        .photo-gallery img { width: 300px; height: 200px; object-fit: cover; border-radius: 8px; flex-shrink: 0; background: #ddd; }
        
        .container { padding: 20px; max-width: 600px; margin: auto; }
        .room-card { background: white; border-radius: 15px; padding: 25px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); margin-bottom: 30px; }
        
        .price-tag { background: #e74c3c; color: white; padding: 5px 15px; border-radius: 20px; display: inline-block; font-size: 20px; margin: 10px 0; }
        .facilities { font-weight: bold; color: #2c3e50; margin: 10px 0; }
        
        .btn-call { background: #27ae60; color: white; padding: 18px 30px; text-decoration: none; border-radius: 50px; display: inline-block; margin-top: 20px; font-weight: bold; font-size: 18px; box-shadow: 0 4px 10px rgba(39, 174, 96, 0.3); }
        
        input, select { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; }
        .note-text { font-size: 13px; color: #7f8c8d; font-style: italic; margin: 10px 0; }
        
        #map-container { margin-top: 20px; border-radius: 15px; overflow: hidden; border: 2px solid #1a252f; height: 350px; }
    </style>
</head>
<body>

<header>
    <h1>Anshul Palace and Restaurant</h1>
    <h3>address silkyaraband yamunotri rood</h3>
    <p>उत्तम सेवा, बेहतरीन अनुभव</p>
</header>

<div class="photo-gallery">
    <img src="https:https://lh3.googleusercontent.com/pw/AP1GczMXWwbD5Iuh7Xy01EAd2W2zu5goyQd431BfWHh8m6jA9atukPys3J3k0_PmLMmJQiibpo8oxpRDcZddAVoCCs0PopUVyxYQILP3mJ-LjYm5nE6WyIUAuhP_kvi-paC7Kt95bPZDn_Rixjb1fzmwQkrX=w720-h956-s-no-gm?authuser=0Room View">
    <img src="https://photos.app.goo.gl/444NxDYT4HP2pZaV6Room View">
    <img src="https://maps.app.goo.gl/5mwbwwkVXEkgGJER8?g_st=acRoom view">
    <img src="https://maps.app.goo.gl/WgLq9Xo4HA3kJdSn8?g_st=acHotel view">
</div>

<div class="container">
    <div class="room-card">
        <h2>Medium Budget Room</h2>
        <div class="facilities">अटैच लैट्रिन बाथरूम</div>
        <div class="price-tag">₹1000 / दिन</div>
        
        <hr style="border: 0; border-top: 1px solid #eee; margin: 20px 0;">
        
        <form id="bookingForm">
            <input type="text" id="custName" placeholder="आपका पूरा नाम" required>
            <label style="display:block; text-align:left; margin-top:10px; font-size:14px;">बुकिंग की तारीख (4 दिन पहले बुकिंग अनिवार्य):</label>
            <input type="date" id="bookingDate" required>
            <input type="number" id="guests" placeholder="मेहमान (अधिकतम 5)" min="1" max="10" required>
            <p class="note-text">⚠️ नोट: रूम में थोड़ा मैनेज करना पड़ेगा।</p>
            
            <button type="button" onclick="checkBooking()" style="background:#1a252f; color:white; padding:15px; width:100%; border:none; border-radius:8px; cursor:pointer; font-size:16px;">बुकिंग के लिए आगे बढ़ें</button>
        </form>

        <div id="callSection" style="display:none; margin-top:20px; padding:20px; background:#f0fff4; border-radius:10px;">
            <p style="color:#27ae60; font-weight:bold;">अंतिम चरण: बुकिंग पक्की करने के लिए अभी कॉल करें!</p>
            <a href="tel:+919548194621" class="btn-call">📞 अभी कॉल करें</a>
            <a href="tel:+917983864212" class="btn-call">📞 अभी कॉल करें</a>
        </div>
    </div>

<div class="confirm-note">
                      
                <h2> Your booking will be confirmed after discussion on call<h2>
            
            </div>
        </div>
    </div>
</div>
<div class="confirm-note">
                      
            </div>
        </div>
    </div>
    <h3 style="margin-top:40px;">होटल की लोकेशन</h3>
    <div id="map-container">
        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3419.673898145293!2d78.4371444!3d30.7317769!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3908ebe186359555%3A0xc39f28987114d6!2sAnshul%20palace%20and%20restaurant!5e0!3m2!1sen!2sin!4v1714567890123" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
    </div>
    <p style="margin-bottom: 50px;"></p>
</div>

<script>
    const datePicker = document.getElementById('bookingDate');
    const today = new Date();
    const minDay = new Date();
    minDay.setDate(today.getDate() + 6); 
    datePicker.min = minDay.toISOString().split("T")[0];

    function checkBooking() {
        const name = document.getElementById('custName').value;
        const guestCount = document.getElementById('guests').value;
        const selectedDate = datePicker.value;

        if(!name || !selectedDate || !guestCount) {
            alert("कृपया सभी जानकारी भरें।");
            return;
        }

        if (guestCount > 5) {
            alert("(one room maximum 5 person) माफ कीजिये, एक रूम में अधिकतम 5 लोग ही रह सकते हैं। कृपया संख्या कम करें।");
        } else {
            document.getElementById('callSection').style.display = 'block';
            window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
        }
    }
</script>

</body>
</html>
Copied!
