# KBS-Task-Facebook-UI-clone
<br>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Facebook UI Clone</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.1/css/all.min.css">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, Helvetica, sans-serif;
}

body {
    background: #f0f2f5;
}

/* ================= NAVBAR ================= */
.navbar {
    height: 56px;
    background: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 15px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 100;
}

.nav-left {
    display: flex;
    align-items: center;
    gap: 10px;
}

.nav-left i {
    font-size: 32px;
    color: #1877f2;
}

.search {
    background: #f0f2f5;
    padding: 8px 12px;
    border-radius: 20px;
}

.search input {
    border: none;
    outline: none;
    background: none;
}

.nav-center i {
    font-size: 22px;
    margin: 0 20px;
    color: #65676b;
    cursor: pointer;
}

.nav-center i:hover {
    color: #1877f2;
}

.nav-right i {
    font-size: 20px;
    margin-left: 15px;
    background: #e4e6eb;
    padding: 10px;
    border-radius: 50%;
    cursor: pointer;
}

/* ================= MAIN LAYOUT ================= */
.main {
    display: flex;
    margin-top: 60px;
}

/* ================= LEFT SIDEBAR ================= */
.sidebar {
    width: 250px;
    padding: 15px;
}

.sidebar div {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px;
    border-radius: 8px;
    cursor: pointer;
}

.sidebar div:hover {
    background: #e4e6eb;
}

/* ================= FEED ================= */
.feed {
    flex: 1;
    max-width: 600px;
    margin: auto;
}

/* ================= STORY ================= */
.stories {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

.story {
    background: white;
    width: 110px;
    height: 180px;
    border-radius: 10px;
    display: flex;
    align-items: flex-end;
    padding: 10px;
    font-weight: bold;
    box-shadow: 0 1px 3px rgba(0,0,0,0.2);
}

/* ================= CREATE POST ================= */
.create-post {
    background: white;
    padding: 15px;
    border-radius: 10px;
    margin-bottom: 15px;
}

.create-post input {
    width: 100%;
    padding: 10px;
    border-radius: 20px;
    border: none;
    background: #f0f2f5;
    outline: none;
}

/* ================= POST ================= */
.post {
    background: white;
    border-radius: 10px;
    padding: 15px;
    margin-bottom: 15px;
}

.post h4 {
    margin-bottom: 10px;
}

.post p {
    margin-bottom: 10px;
}

.actions {
    display: flex;
    justify-content: space-around;
    border-top: 1px solid #ddd;
    padding-top: 10px;
}

.actions button {
    border: none;
    background: none;
    cursor: pointer;
    font-size: 15px;
    color: #65676b;
}

.actions button.active {
    color: #1877f2;
    font-weight: bold;
}

/* ================= RIGHT SIDEBAR ================= */
.rightbar {
    width: 250px;
    padding: 15px;
}

.rightbar h4 {
    margin-bottom: 10px;
}
</style>
</head>

<body>

<!-- ================= NAVBAR ================= -->
<div class="navbar">
    <div class="nav-left">
        <i class="fa-brands fa-facebook"></i>
        <div class="search">
            <input type="text" placeholder="Search Facebook">
        </div>
    </div>

    <div class="nav-center">
        <i class="fa-solid fa-house"></i>
        <i class="fa-solid fa-user-group"></i>
        <i class="fa-solid fa-tv"></i>
        <i class="fa-solid fa-store"></i>
    </div>

    <div class="nav-right">
        <i class="fa-solid fa-plus"></i>
        <i class="fa-solid fa-comment"></i>
        <i class="fa-solid fa-bell"></i>
    </div>
</div>

<!-- ================= MAIN ================= -->
<div class="main">

    <!-- LEFT -->
    <div class="sidebar">
        <div><i class="fa-solid fa-user"></i> Profile</div>
        <div><i class="fa-solid fa-user-group"></i> Friends</div>
        <div><i class="fa-solid fa-clock"></i> Memories</div>
        <div><i class="fa-solid fa-bookmark"></i> Saved</div>
        <div><i class="fa-solid fa-flag"></i> Pages</div>
    </div>

    <!-- FEED -->
    <div class="feed">

        <!-- STORIES -->
        <div class="stories">
            <div class="story">Your Story</div>
            <div class="story">Friend 1</div>
            <div class="story">Friend 2</div>
            <div class="story">Friend 3</div>
        </div>

        <!-- CREATE POST -->
        <div class="create-post">
            <input type="text" placeholder="What's on your mind?">
        </div>

        <!-- POST -->
        <div class="post">
            <h4>Satyam Chaurasiya</h4>
            <p>This is a Facebook UI clone post.</p>

            <div class="actions">
                <button onclick="likePost(this)">Like</button>
                <button onclick="commentPost()">Comment</button>
                <button onclick="sharePost()">Share</button>
            </div>
        </div>

        <div class="post">
            <h4>Friend Name</h4>
            <p>Hello! Welcome to Facebook clone.</p>

            <div class="actions">
                <button onclick="likePost(this)">Like</button>
                <button onclick="commentPost()">Comment</button>
                <button onclick="sharePost()">Share</button>
            </div>
        </div>

    </div>

    <!-- RIGHT -->
    <div class="rightbar">
        <h4>Contacts</h4>
        <p>Friend 1</p>
        <p>Friend 2</p>
        <p>Friend 3</p>
    </div>

</div>

<script>
function likePost(btn) {
    btn.classList.toggle("active");
    btn.innerText = btn.classList.contains("active") ? "Liked 👍" : "Like 👍";
}

function commentPost() {
    alert("Comment feature UI only");
}

function sharePost() {
    alert("Post shared!");
}
</script>

</body>
</html>
