<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wiki Spaces</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f0f0f0;
        }
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 20px;
        }
        .card {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            cursor: pointer;
            position: relative;
            aspect-ratio: 5 / 7;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
        }
        .card-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .card-title {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: rgba(0, 0, 0, 0.6);
            color: white;
            padding: 8px;
            margin: 0;
            font-size: 16px;
            font-weight: bold;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .tag {
            position: absolute;
            top: 8px;
            right: 8px;
            background-color: #e0e0e0;
            color: #333;
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 12px;
        }

        /* Mobile styles */
        @media (max-width: 767px) {
            .grid-container {
                grid-template-columns: repeat(2, 1fr);
                gap: 10px;
            }
            .card {
                aspect-ratio: auto;
                height: 0;
                padding-bottom: calc(100% * 7 / 5); /* Maintain 5:7 aspect ratio */
            }
            .card-image {
                position: absolute;
                top: 0;
                left: 0;
                width: 100%;
                height: 100%;
            }
            .card-title {
                font-size: 14px;
            }
            .tag {
                font-size: 10px;
            }
        }

        /* Adjust for very small screens */
        @media (max-width: 350px) {
            .grid-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="grid-container">
        <a href="https://ddv-admin.sg.larksuite.com/wiki/GBKfwAxCEiwgS7kKoj3lxqGugBd?from=from_copylink" class="card">
            <img src="https://lh3.googleusercontent.com/d/1VaOLD5e2_GChNpb1vvwNkA-tvNI-98Y3" alt="VFXANH" class="card-image">
            <h2 class="card-title">VFXANH</h2>
        </a>
        <a href="https://www.google.com/" class="card">
            <img src="https://lh3.googleusercontent.com/d/1VaOLD5e2_GChNpb1vvwNkA-tvNI-98Y3" alt="NEG.VN" class="card-image">
            <h2 class="card-title">NEG.VN</h2>
        </a>
        <a href="https://www.google.com/" class="card">
            <img src="/api/placeholder/180/120" alt="TỔNG HỢP GHI CHÚ IT" class="card-image">
            <h2 class="card-title">TỔNG HỢP GHI CHÚ IT</h2>
        </a>
        <a href="https://www.google.com/" class="card">
            <img src="/api/placeholder/180/120" alt="DIDONGVIET" class="card-image">
            <h2 class="card-title">DIDONGVIET</h2>
        </a>
        <a href="https://www.google.com/" class="card">
            <img src="/api/placeholder/180/120" alt="CTKM test" class="card-image">
            <h2 class="card-title">CTKM test</h2>
            <span class="tag">Quyền truy cập dễ</span>
        </a>
        <a href="https://www.google.com/" class="card">
            <img src="/api/placeholder/180/120" alt="Giao diện Misa eshop" class="card-image">
            <h2 class="card-title">Giao diện Misa eshop</h2>
        </a>
    </div>
</body>
</html>