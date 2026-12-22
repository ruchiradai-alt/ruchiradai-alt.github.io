
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Profile</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, "Tahoma", sans-serif;
            background-color: #ffffff;
            color: #24292f;
            margin: 0;
            padding: 35px 5%;
        }

        .container {
            max-width: 1000px;
            margin: auto;
        }

        /* ชื่อด้านบน */
        .username {
            color: #0969da;
            font-size: 30px;
            font-weight: bold;
            border-bottom: 1px solid #d8dee4;
            padding-bottom: 10px;
            margin-bottom: 25px;
        }

        /* หัวข้อ Profile */
        h1 {
            font-size: 30px;
            border-bottom: 1px solid #d8dee4;
            padding-bottom: 12px;
        }

        /* หัวข้อย่อย */
        h2 {
            font-size: 23px;
            border-bottom: 1px solid #d8dee4;
            padding-bottom: 8px;
            margin-top: 25px;
        }

        /* เส้นคั่น */
        hr {
            border: none;
            border-top: 4px solid #e1e4e8;
            margin: 25px 0;
        }

        /* ข้อมูลส่วนตัว */
        ul {
            line-height: 2;
            font-size: 16px;
        }

        /* รูปภาพ */
        .profile-image {
            width: 100%;
            height: auto;
            display: block;
            margin-top: 15px;
            border-radius: 2px;
        }

        /* หน้าจอมือถือ */
        @media (max-width: 600px) {
            body {
                padding: 20px;
            }

            .username {
                font-size: 25px;
            }

            h1 {
                font-size: 25px;
            }

            h2 {
                font-size: 20px;
            }
        }
    </style>
</head>

<body>

    <div class="container">

        <!-- ชื่อผู้ใช้ -->
        <div class="username">
            MyProfile
        </div>

        <!-- Profile -->
        <h1>Profile (โปรไฟล์)</h1>

        <hr>

        <!-- ข้อมูลส่วนตัว -->
        <h2>ข้อมูลส่วนตัว</h2>

        <ul>
            <li>ชื่อ: [รุจิรดา เอี่ยมรักษา]</li>
            <li>ชื่อเล่น: [เพลง]</li>
            <li>คณะ / สาขา: [คณะวิทยาศาสตร์ ศรีราชา/วิทยาการคอมพิวเตอร์]</li>
        </ul>

        <hr>

        <!-- รูปภาพ -->
        <h2>รูปของฉัน 🔗</h2>

        <img src="profile.jpg"
             alt="รูปโปรไฟล์ของฉัน"
             class="profile-image">

    </div>

</body>
</html>
