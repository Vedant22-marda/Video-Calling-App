WebRTC Local Loopback + Measurement + Live Stats

This project demonstrates a WebRTC local loopback connection that streams video from your webcam to itself, with no external signaling or servers required. It also includes an interactive measurement overlay and a live performance stats panel displaying bitrate and frame rate in real time.

Features

Local loopback WebRTC call: Uses two peer connections (pc1 and pc2) to simulate a full WebRTC session locally.
Video measurement overlay: Click on two points on the video to measure pixel distance between them.
Live bitrate and FPS overlay: Continuously monitors and displays video bitrate (kbps) and frame rate (fps).
Lightweight and self-contained: Pure HTML, CSS, and JavaScript with no dependencies.

How It Works

When you click “Start Local Call,” the app:

Captures video from your webcam (getUserMedia).

Creates two RTCPeerConnection objects (pc1 and pc2).

Connects them locally using generated SDP offers/answers and ICE candidates.

Displays the looped video stream in the remote video element.

A stats loop periodically queries pc1.getStats() to calculate:

Bitrate = change in bytes sent divided by change in time.

FPS = change in frames sent per second.

The overlay canvas:

Displays the live stats.

Lets you click two points on the video to measure pixel distances.


Usage

Run Locally

Save the HTML file (for example, index.html), then open it directly in a supported browser.

Note: Most browsers require HTTPS or localhost for camera access.