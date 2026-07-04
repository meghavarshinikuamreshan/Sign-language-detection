Real-Time Sign Language Detection

A Flask web app that tracks hand movements in real time through your webcam, built as a first step toward real-time sign language recognition. It uses MediaPipe to detect hand landmarks and OpenCV to process the video feed live in the browser.

What it does

- Captures live video from your webcam
- Detects hands in each frame using MediaPipe
- Draws hand landmarks and connections directly on the video feed
- Streams the processed video to the browser in real time

Right now this is focused on hand tracking as the foundation for sign detection. The actual sign classification, mapping hand shapes to specific signs, hasn't been built yet.

Files in this repo

- app.py runs the Flask app. It captures webcam frames, runs MediaPipe hand detection on them, and streams the output.
- index.html displays the live video feed.
- requirements.txt lists the Python packages needed: Flask, OpenCV, MediaPipe, TensorFlow, NumPy, and Flask-CORS.
- Dockerfile sets up the container for running the app.
- vercel.json is the deployment config.

Everything is kept flat in the root of the repo right now. To actually run the app, Flask expects index.html to live inside a templates folder, so you'd need to move it there first.

Running it locally

git clone https://github.com/meghavarshinikuamreshan/sign-language-detection.git
cd sign-language-detection
pip install -r requirements.txt
python app.py

Then open http://127.0.0.1:5000 in your browser. You'll need a webcam connected for the video feed to work.

Running it with Docker

docker build -t sign-language-detection .
docker run -p 5000:5000 sign-language-detection

Keep in mind that accessing the webcam from inside a Docker container needs extra device configuration and won't work out of the box on every platform.

License

Not licensed yet.
