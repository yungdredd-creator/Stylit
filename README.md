# Stylit
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Stylit - Trend Your Style</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>

    <div class="app_videos">
        <section class="video_container">
            <video class="video_player" src="https://assets.mixkit.co/videos/preview/mixkit-girl-in-neon-lighting-in-the-city-21815-large.mp4" loop onclick="this.paused ? this.play() : this.pause()"></video>
            
            <div class="video_sidebar">
                <div class="icon_group">
                    <i class="fas fa-heart"></i>
                    <span>12.5k</span>
                </div>
                <div class="icon_group">
                    <i class="fas fa-comment-dots"></i>
                    <span>842</span>
                </div>
                <div class="icon_group">
                    <i class="fas fa-share"></i>
                    <span>Share</span>
                </div>
            </div>

            <div class="video_footer">
                <div class="footer_text">
                    <h3>@style_icon</h3>
                    <p>Late night neon vibes #stylit #fashion</p>
                    <div class="ticker">
                        <i class="fas fa-music"></i>
                        <marquee>Original Sound - @style_icon</marquee>
                    </div>
                </div>
                <img class="record_logo" src="https://static.thenounproject.com/png/934821-200.png" alt="disk">
            </div>
        </section>
        <section class="video_container">
            <video class="video_player" src="https://assets.mixkit.co/videos/preview/mixkit-fashion-model-walking-on-a-rooftop-32367-large.mp4" loop onclick="this.paused ? this.play() : this.pause()"></video>
            <div class="video_sidebar">...</div>
            <div class="video_footer">...</div>
        </section>
    </div>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: black;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: sans-serif;
}

/* Main Container */
.app_videos {
    width: 100%;
    max-width: 450px; /* Mobile width */
    height: 100vh;
    background-color: white;
    overflow-y: scroll;
    scroll-snap-type: y mandatory; /* The TikTok scroll effect */
    position: relative;
}

/* Individual Video Section */
.video_container {
    position: relative;
    width: 100%;
    height: 100%;
    scroll-snap-align: start;
    background-color: black;
}

.video_player {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Sidebar Icons */
.video_sidebar {
    position: absolute;
    right: 10px;
    bottom: 80px;
    color: white;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.icon_group {
    margin-bottom: 20px;
    text-align: center;
}

.icon_group i {
    font-size: 30px;
    margin-bottom: 5px;
}

.icon_group span {
    font-size: 12px;
    font-weight: 600;
}

/* Bottom Information */
.video_footer {
    position: absolute;
    bottom: 20px;
    left: 20px;
    color: white;
    width: 80%;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
}

.footer_text h3 {
    margin-bottom: 10px;
}

.footer_text p {
    font-size: 14px;
    margin-bottom: 10px;
}

.ticker {
    display: flex;
    align-items: center;
}

.ticker marquee {
    width: 150px;
    margin-left: 10px;
}

/* Rotating Disk Animation */
.record_logo {
    height: 45px;
    filter: invert(1);
    animation: rotateRecord infinite 5s linear;
}

@keyframes rotateRecord {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

