<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Location Tracker</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            padding: 40px;
            max-width: 500px;
            width: 100%;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 30px;
            font-size: 2.5em;
        }

        .status {
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            font-weight: bold;
            font-size: 1.1em;
        }

        .status.granted { background: #d4edda; color: #155724; }
        .status.denied { background: #f8d7da; color: #721c24; }
        .status.loading { background: #fff3cd; color: #856404; }

        .coords {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            font-family: 'Courier New', monospace;
            font-size: 1.1em;
            text-align: left;
        }

        button {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 1.1em;
            cursor: pointer;
            transition: transform 0.2s;
            margin: 10px;
        }

        button:hover {
            transform: translateY(-2px);
        }

        button:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .map-container {
            margin-top: 20px;
            height: 300px;
            border-radius: 10px;
            overflow: hidden;
            background: #e9ecef;
            display: none;
        }

        #map {
            width: 100%;
            height: 100%;
        }

        .accuracy {
            font-size: 0.9em;
            color: #666;
            margin-top: 10px;
        }

        .share-link {
            margin: 20px 0;
            padding: 15px;
            background: #e7f3ff;
            border-radius: 10px;
            word-break: break-all;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>📍 Location Tracker</h1>
        
        <div id="status" class="status loading">Click "Get Location" to start</div>
        
        <div id="coordinates" class="coords" style="display: none;">
            <strong>Latitude:</strong> <span id="lat">-</span><br>
            <strong>Longitude:</strong> <span id="lon">-</span><br>
            <strong>Accuracy:</strong> <span id="accuracy">-</span> meters
        </div>

        <button id="getLocationBtn">Get My Location</button>
        <button id="watchLocationBtn" disabled>Start Tracking</button>
        <button id="stopTrackingBtn" disabled>Stop Tracking</button>

        <div id="shareSection" class="share-link" style="display: none;">
            <strong>Share this location:</strong><br>
            <a id="shareLink" href="#" target="_blank"></a>
        </div>

        <div class="map-container">
            <div id="map"></div>
        </div>
    </div>

    <script>
        let watchId = null;
        let map = null;
        let marker = null;

        // Replace with your Google Maps API key (get one from console.cloud.google.com)
        const GOOGLE_MAPS_API_KEY = 'YOUR_GOOGLE_MAPS_API_KEY';

        const statusEl = document.getElementById('status');
        const coordsEl = document.getElementById('coordinates');
        const latEl = document.getElementById('lat');
        const lonEl = document.getElementById('lon');
        const accuracyEl = document.getElementById('accuracy');
        const getLocationBtn = document.getElementById('getLocationBtn');
        const watchLocationBtn = document.getElementById('watchLocationBtn');
        const stopTrackingBtn = document.getElementById('stopTrackingBtn');
        const shareSection = document.getElementById('shareSection');
        const shareLinkEl = document.getElementById('shareLink');
        const mapContainer = document.querySelector('.map-container');
        const mapEl = document.getElementById('map');

        // Check geolocation support
        if (!navigator.geolocation) {
            statusEl.textContent = 'Geolocation is not supported by this browser.';
            statusEl.className = 'status denied';
        }

        // Single location request
        getLocationBtn.addEventListener('click', () => {
            statusEl.textContent = 'Getting location...';
            statusEl.className = 'status loading';
            
            navigator.geolocation.getCurrentPosition(
                showPosition,
                showError,
                { enableHighAccuracy: true, timeout: 10000, maximumAge: 60000 }
            );
        });

        // Continuous tracking
        watchLocationBtn.addEventListener('click', () => {
            statusEl.textContent = 'Tracking location...';
            statusEl.className = 'status granted';
            
            watchId = navigator.geolocation.watchPosition(
                showPosition,
                showError,
                { enableHighAccuracy: true, timeout: 5000, maximumAge: 0 }
            );

            watchLocationBtn.disabled = true;
            stopTrackingBtn.disabled = false;
        });

        stopTrackingBtn.addEventListener('click', () => {
            if (watchId) {
                navigator.geolocation.clearWatch(watchId);
                watchId = null;
            }
            statusEl.textContent = 'Tracking stopped';
            watchLocationBtn.disabled = false;
            stopTrackingBtn.disabled = true;
        });

        function showPosition(position) {
            const lat = position.coords.latitude;
            const lon = position.coords.longitude;
            const accuracy = position.coords.accuracy;

            latEl.textContent = lat.toFixed(6);
            lonEl.textContent = lon.toFixed(6);
            accuracyEl.textContent = accuracy.toFixed(0);

            coordsEl.style.display = 'block';
            statusEl.textContent = 'Location found!';
            statusEl.className = 'status granted';

            // Update share link
            const shareUrl = `${window.location.href.split('?')[0]}?lat=${lat}&lon=${lon}`;
            shareLinkEl.href = shareUrl;
            shareLinkEl.textContent = shareUrl;
            shareSection.style.display = 'block';

            // Show map
            showMap(lat, lon);

            console.log('Location:', { lat, lon, accuracy, timestamp: new Date(position.timestamp) });
        }

        function showError(error) {
            let message = '';
            switch(error.code) {
                case error.PERMISSION_DENIED:
                    message = 'Location access denied';
                    break;
                case error.POSITION_UNAVAILABLE:
                    message = 'Location information unavailable';
                    break;
                case error.TIMEOUT:
                    message = 'Location request timed out';
                    break;
                default:
                    message = 'Unknown error occurred';
            }
            statusEl.textContent = message;
            statusEl.className = 'status denied';
        }

        async function showMap(lat, lon) {
            if (!map) {
                // Load Google Maps dynamically
                await loadGoogleMaps();
            }
            
            mapContainer.style.display = 'block';
            
            if (!map) {
                map = new google.maps.Map(mapEl, {
                    zoom: 15,
                    center: { lat, lng: lon },
                    mapTypeId: 'roadmap'
                });
            } else {
                map.setCenter({ lat, lng: lon });
                map.setZoom(15);
            }

            if (marker) {
                marker.setPosition({ lat, lng: lon });
            } else {
                marker = new google.maps.Marker({
                    position: { lat, lng: lon },
                    map: map,
                    title: 'Your Location'
                });
            }
        }

        async function loadGoogleMaps() {
            if (window.google && window.google.maps) return;

            return new Promise((resolve) => {
                const script = document.createElement('script');
                script.src = `https://maps.googleapis.com/maps/api/js?key=${GOOGLE_MAPS_API_KEY}&callback=initMap`;
                script.async = true;
                script.defer = true;
                script.onerror = () => {
                    statusEl.textContent = 'Failed to load map';
                    statusEl.className = 'status denied';
                };
                window.initMap = resolve;
                document.head.appendChild(script);
            });
        }

        // Load location from URL params on page load
        window.addEventListener('load', () => {
            const urlParams = new URLSearchParams(window.location.search);
            const lat = urlParams.get('lat');
            const lon = urlParams.get('lon');
            
            if (lat && lon) {
                showMap(parseFloat(lat), parseFloat(lon));
                latEl.textContent = lat;
                lonEl.textContent = lon;
                coordsEl.style.display = 'block';
                shareSection.style.display = 'block';
            }
        });
    </script>
</body>
</html># Hiresh-
