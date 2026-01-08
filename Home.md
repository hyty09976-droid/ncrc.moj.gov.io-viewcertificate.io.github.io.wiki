<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>View Photo</title>
    <style>
        /* Reset default margins and paddings */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Full-screen body with flex to center the image */
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #f0f0f0; /* light gray background */
            font-family: Arial, sans-serif;
        }

        /* Image styling */
        .photo-container img {
            max-width: 90%;
            max-height: 90%;
            border-radius: 10px; /* rounded corners */
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            object-fit: contain;
        }
    </style>
</head>
<body>
    <div class="photo-container">
        <img src="your-photo.jpg" alt="Single Photo">
    </div>
</body>
</html>
