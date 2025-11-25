# T-o-Gaming-FF
Free Fire Event &amp; Update 
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <!-- Title intentionally removed -->
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="Free Fire Events - Clean Image URLs Only" />
  <style>
    /* Basic inline styles to approximate original layout */
    body { font-family: Arial, Helvetica, sans-serif; margin: 20px; background:#f7f7f7; color:#111; }
    .container { max-width:900px; margin:0 auto; background:#fff; padding:20px; border-radius:8px; box-shadow:0 2px 8px rgba(0,0,0,0.06); }
    h1 { font-size:20px; margin:0 0 12px 0; }
    .controls { margin:10px 0 18px 0; }
    select { padding:8px; border-radius:6px; border:1px solid #ccc; }
    .info { display:flex; gap:20px; margin:10px 0; }
    .box { padding:12px; border:1px solid #e2e2e2; border-radius:6px; background:#fafafa; flex:1; text-align:center; }
    .events-list { margin-top:16px; min-height:120px; border:1px dashed #e6e6e6; padding:12px; border-radius:6px; background:#fff; }
    .small { font-size:13px; color:#666; margin-top:8px; }
    .refresh-btn { display:inline-block; margin-left:10px; padding:8px 12px; border-radius:6px; border:1px solid #ccc; cursor:pointer; background:#f0f0f0; }
  </style>
</head>
<body>
  <div class="container">
    <!-- Title removed per request -->
    <h1>Free Fire Events - Clean Image URLs Only</h1>

    <div class="controls">
      <label for="region">Select Region:</label>
      <select id="region" name="region">
        <option>INDIA</option>
        <option>BRAZIL</option>
        <option>UNITED STATES</option>
        <option>SOUTH AMERICA</option>
        <option>NORTH AMERICA</option>
        <option>INDONESIA</option>
        <option>BANGLADESH</option>
        <option>MIDDLE EAST</option>
        <option>EUROPE</option>
        <option>CIS</option>
        <option>RUSSIA</option>
        <option>SINGAPORE</option>
        <option>THAILAND</option>
        <option>VIETNAM</option>
        <option>PAKISTAN</option>
        <option>TAIWAN</option>
      </select>
      <button class="refresh-btn" id="refreshBtn" type="button">Refresh Events</button>
    </div>

    <div class="info">
      <div class="box">
        <div class="label">Date</div>
        <div id="date">--</div>
      </div>
      <div class="box">
        <div class="label">Time</div>
        <div id="time">--</div>
      </div>
      <div class="box">
        <div class="label">Events</div>
        <div id="eventsCount">0</div>
      </div>
    </div>

    <div class="small">Cache: <span id="cacheStatus">Active</span></div>

    <div class="events-list" id="eventsList">
      Loading Free Fire Events...
    </div>

    <p class="small">This tool displays only valid image URLs with proper extensions (.png, .jpg, .jpeg, .webp). All invalid URLs and duplicates are automatically filtered out.</p>

    <!-- Note: developer/source info removed per request -->
  </div>

  <script>
    // Minimal client-side behavior to update time/date and allow refresh.
    (function(){
      const dateEl = document.getElementById('date');
      const timeEl = document.getElementById('time');
      const eventsCountEl = document.getElementById('eventsCount');
      const eventsList = document.getElementById('eventsList');
      const refreshBtn = document.getElementById('refreshBtn');
      const regionSel = document.getElementById('region');

      function updateDateTime() {
        const now = new Date();
        dateEl.textContent = now.toLocaleDateString();
        timeEl.textContent = now.toLocaleTimeString();
      }

      function loadEvents() {
        // Original site likely fetches events from an API.
        // Here we simulate an empty result (as seen on the page).
        eventsList.textContent = 'No events found for the selected region.';
        eventsCountEl.textContent = '0';
      }

      refreshBtn.addEventListener('click', function(){
        eventsList.textContent = 'Loading Free Fire Events...';
        setTimeout(loadEvents, 600);
      });

      regionSel.addEventListener('change', function(){
        eventsList.textContent = 'Loading Free Fire Events...';
        setTimeout(loadEvents, 600);
      });

      updateDateTime();
      setInterval(updateDateTime, 1000);
      loadEvents();
    })();
  </script>
</body>
</html>
