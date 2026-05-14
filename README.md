[wei.html](https://github.com/user-attachments/files/27741558/wei.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>美央创新科技有限公司 | 创意设计 & 开发</title>
    <style>
        /* ========== 全局重置 & 变量 ========== */
        :root {
            --primary: #6c5ce7;
            --primary-dark: #5a4bd1;
            --secondary: #00cec9;
            --accent: #fd79a8;
            --dark: #2d3436;
            --light: #f5f6fa;
            --gray: #636e72;
            --white: #ffffff;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            --shadow-hover: 0 20px 40px rgba(108, 92, 231, 0.2);
            --radius: 16px;
            --transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif;
            color: var(--dark);
            background: var(--light);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul { list-style: none; }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h2 {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 12px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-title p {
            color: var(--gray);
            font-size: 1.1rem;
            max-width: 500px;
            margin: 0 auto;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 14px 32px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            border: none;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--white);
            box-shadow: 0 4px 15px rgba(108, 92, 231, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(108, 92, 231, 0.5);
        }

        .btn-outline {
            background: transparent;
            color: var(--white);
            border: 2px solid rgba(255, 255, 255, 0.5);
        }

        .btn-outline:hover {
            background: var(--white);
            color: var(--primary);
            border-color: var(--white);
            transform: translateY(-3px);
        }

        /* ========== 导航栏 ========== */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            padding: 20px 0;
            transition: var(--transition);
        }

        .navbar.scrolled {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            padding: 12px 0;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
        }

        .navbar .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--white);
            transition: var(--transition);
        }

        .navbar.scrolled .logo {
            color: var(--primary);
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            gap: 36px;
            align-items: center;
        }

        .nav-links a {
            color: rgba(255, 255, 255, 0.85);
            font-weight: 500;
            transition: var(--transition);
            position: relative;
            font-size: 0.95rem;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--secondary);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .navbar.scrolled .nav-links a {
            color: var(--dark);
        }

        .navbar.scrolled .nav-links a:hover {
            color: var(--primary);
        }

        .nav-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
            padding: 5px;
        }

        .nav-toggle span {
            width: 28px;
            height: 3px;
            background: var(--white);
            border-radius: 3px;
            transition: var(--transition);
        }

        .navbar.scrolled .nav-toggle span {
            background: var(--dark);
        }

        /* ========== Hero 区域 ========== */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, #2d3436 0%, #6c5ce7 50%, #00cec9 100%);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(253, 121, 168, 0.3), transparent 70%);
            top: -100px;
            right: -100px;
            border-radius: 50%;
            animation: float 6s ease-in-out infinite;
        }

        .hero::after {
            content: '';
            position: absolute;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(0, 206, 201, 0.2), transparent 70%);
            bottom: -50px;
            left: -50px;
            border-radius: 50%;
            animation: float 8s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-30px) scale(1.05); }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 700px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            padding: 8px 20px;
            border-radius: 50px;
            color: var(--white);
            font-size: 0.9rem;
            margin-bottom: 24px;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .hero-badge .dot {
            width: 8px;
            height: 8px;
            background: var(--secondary);
            border-radius: 50%;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        .hero h1 {
            font-size: 4rem;
            font-weight: 900;
            color: var(--white);
            line-height: 1.1;
            margin-bottom: 24px;
        }

        .hero h1 .highlight {
            background: linear-gradient(135deg, var(--secondary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero p {
            font-size: 1.2rem;
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 40px;
            max-width: 520px;
        }

        .hero-buttons {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .hero-stats {
            display: flex;
            gap: 48px;
            margin-top: 60px;
            padding-top: 40px;
            border-top: 1px solid rgba(255, 255, 255, 0.15);
        }

        .stat h3 {
            font-size: 2rem;
            color: var(--white);
            font-weight: 800;
        }

        .stat p {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.6);
            margin-bottom: 0;
        }

        /* 滚动指示器 */
        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 2;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.8rem;
            animation: bounce 2s ease-in-out infinite;
        }

        .scroll-indicator .mouse {
            width: 24px;
            height: 38px;
            border: 2px solid rgba(255, 255, 255, 0.4);
            border-radius: 12px;
            position: relative;
        }

        .scroll-indicator .mouse::after {
            content: '';
            position: absolute;
            width: 4px;
            height: 8px;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 2px;
            top: 6px;
            left: 50%;
            transform: translateX(-50%);
            animation: scrollDown 2s ease-in-out infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(10px); }
        }

        @keyframes scrollDown {
            0% { opacity: 1; top: 6px; }
            100% { opacity: 0; top: 20px; }
        }

        /* ========== 服务区域 ========== */
        .services {
            padding: 120px 0;
            background: var(--white);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--light);
            border-radius: var(--radius);
            padding: 40px 30px;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
            border: 1px solid transparent;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            transform: scaleX(0);
            transition: var(--transition);
        }

        .service-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-hover);
            border-color: rgba(108, 92, 231, 0.1);
            background: var(--white);
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-icon {
            width: 64px;
            height: 64px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            margin-bottom: 24px;
        }

        .service-card:nth-child(1) .service-icon {
            background: linear-gradient(135deg, rgba(108, 92, 231, 0.15), rgba(108, 92, 231, 0.05));
        }
        .service-card:nth-child(2) .service-icon {
            background: linear-gradient(135deg, rgba(0, 206, 201, 0.15), rgba(0, 206, 201, 0.05));
        }
        .service-card:nth-child(3) .service-icon {
            background: linear-gradient(135deg, rgba(253, 121, 168, 0.15), rgba(253, 121, 168, 0.05));
        }
        .service-card:nth-child(4) .service-icon {
            background: linear-gradient(135deg, rgba(255, 159, 67, 0.15), rgba(255, 159, 67, 0.05));
        }

        .service-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 12px;
        }

        .service-card p {
            color: var(--gray);
            font-size: 0.95rem;
            line-height: 1.7;
        }

        /* ========== 作品展示 ========== */
        .portfolio {
            padding: 120px 0;
        }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 30px;
        }

        .portfolio-item {
            border-radius: var(--radius);
            overflow: hidden;
            position: relative;
            cursor: pointer;
            group: true;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .portfolio-item:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-hover);
        }

        .portfolio-img {
            width: 100%;
            height: 280px;
            object-fit: cover;
            display: block;
            transition: var(--transition);
        }

        .portfolio-item:nth-child(1) .portfolio-img {
            background: linear-gradient(135deg, #6c5ce7, #a29bfe);
        }
        .portfolio-item:nth-child(2) .portfolio-img {
            background: linear-gradient(135deg, #00cec9, #81ecec);
        }
        .portfolio-item:nth-child(3) .portfolio-img {
            background: linear-gradient(135deg, #fd79a8, #fab1a0);
        }

        .portfolio-img .img-placeholder {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: rgba(255, 255, 255, 0.8);
        }

        .portfolio-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
            padding: 30px;
            transform: translateY(20px);
            opacity: 0;
            transition: var(--transition);
        }

        .portfolio-item:hover .portfolio-overlay {
            transform: translateY(0);
            opacity: 1;
        }

        .portfolio-overlay h3 {
            color: var(--white);
            font-size: 1.2rem;
            margin-bottom: 4px;
        }

        .portfolio-overlay p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.9rem;
        }

        .portfolio-item:hover .portfolio-img {
            transform: scale(1.05);
        }

        /* ========== 关于区域 ========== */
        .about {
            padding: 120px 0;
            background: var(--white);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
        }

        .about-image {
            position: relative;
        }

        .about-image-main {
            width: 100%;
            height: 450px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: var(--radius);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 6rem;
            position: relative;
            overflow: hidden;
        }

        .about-image-main::before {
            content: '';
            position: absolute;
            width: 200px;
            height: 200px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            top: -50px;
            right: -50px;
        }

        .about-image-main::after {
            content: '';
            position: absolute;
            width: 150px;
            height: 150px;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 50%;
            bottom: -30px;
            left: -30px;
        }

        .about-float-card {
            position: absolute;
            background: var(--white);
            border-radius: 12px;
            padding: 20px;
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            gap: 12px;
            animation: float 4s ease-in-out infinite;
        }

        .about-float-card.card-1 {
            bottom: -20px;
            right: -20px;
        }

        .about-float-card.card-2 {
            top: -20px;
            left: -20px;
            animation-delay: 2s;
        }

        .about-float-card .icon {
            width: 44px;
            height: 44px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            background: linear-gradient(135deg, rgba(108, 92, 231, 0.15), rgba(108, 92, 231, 0.05));
        }

        .about-float-card .info h4 {
            font-size: 1.1rem;
            font-weight: 700;
        }

        .about-float-card .info p {
            font-size: 0.8rem;
            color: var(--gray);
        }

        .about-text h2 {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .about-text h2 span {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .about-text > p {
            color: var(--gray);
            margin-bottom: 30px;
            font-size: 1.05rem;
        }

        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 36px;
        }

        .about-feature {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .about-feature .check {
            width: 24px;
            height: 24px;
            background: linear-gradient(135deg, var(--secondary), #00b894);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 0.75rem;
            flex-shrink: 0;
        }

        .about-feature span {
            font-weight: 500;
            font-size: 0.95rem;
        }

        /* ========== 评价区域 ========== */
        .testimonials {
            padding: 120px 0;
            background: linear-gradient(135deg, #2d3436, #6c5ce7);
            position: relative;
            overflow: hidden;
        }

        .testimonials .section-title h2 {
            background: linear-gradient(135deg, var(--secondary), var(--white));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .testimonials .section-title p {
            color: rgba(255, 255, 255, 0.6);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: var(--radius);
            padding: 36px;
            transition: var(--transition);
        }

        .testimonial-card:hover {
            background: rgba(255, 255, 255, 0.12);
            transform: translateY(-5px);
        }

        .stars {
            color: #f1c40f;
            font-size: 1rem;
            margin-bottom: 16px;
            letter-spacing: 2px;
        }

        .testimonial-card blockquote {
            color: rgba(255, 255, 255, 0.85);
            font-size: 1rem;
            line-height: 1.8;
            margin-bottom: 24px;
            font-style: italic;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .testimonial-avatar {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            font-weight: 700;
            color: var(--white);
        }

        .testimonial-card:nth-child(1) .testimonial-avatar {
            background: linear-gradient(135deg, var(--secondary), #00b894);
        }
        .testimonial-card:nth-child(2) .testimonial-avatar {
            background: linear-gradient(135deg, var(--accent), #e84393);
        }
        .testimonial-card:nth-child(3) .testimonial-avatar {
            background: linear-gradient(135deg, #fdcb6e, #f39c12);
        }

        .testimonial-author-info h4 {
            color: var(--white);
            font-size: 0.95rem;
            font-weight: 600;
        }

        .testimonial-author-info p {
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.85rem;
        }

        /* ========== 联系区域 ========== */
        .contact {
            padding: 120px 0;
            background: var(--white);
        }

        .contact-wrapper {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 60px;
            align-items: start;
        }

        .contact-info h3 {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 16px;
        }

        .contact-info > p {
            color: var(--gray);
            margin-bottom: 36px;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .contact-item-icon {
            width: 52px;
            height: 52px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            background: linear-gradient(135deg, rgba(108, 92, 231, 0.1), rgba(108, 92, 231, 0.05));
            flex-shrink: 0;
        }

        .contact-item-text h4 {
            font-size: 0.85rem;
            color: var(--gray);
            font-weight: 500;
            margin-bottom: 2px;
        }

        .contact-item-text p {
            font-weight: 600;
            font-size: 1rem;
        }

        .contact-form {
            background: var(--light);
            border-radius: var(--radius);
            padding: 40px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 8px;
            color: var(--dark);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 14px 18px;
            border: 2px solid transparent;
            border-radius: 12px;
            font-size: 1rem;
            font-family: inherit;
            background: var(--white);
            transition: var(--transition);
            color: var(--dark);
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 4px rgba(108, 92, 231, 0.1);
        }

        .form-group textarea {
            height: 130px;
            resize: vertical;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .contact-form .btn {
            width: 100%;
            justify-content: center;
            padding: 16px;
            font-size: 1.05rem;
        }

        /* ========== 页脚 ========== */
        .footer {
            background: var(--dark);
            padding: 60px 0 30px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 40px;
            padding-bottom: 40px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .footer-brand .logo {
            margin-bottom: 16px;
            display: inline-block;
        }

        .footer-brand p {
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.9rem;
            line-height: 1.7;
            margin-bottom: 20px;
        }

        .social-links {
            display: flex;
            gap: 12px;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.08);
            display: flex;
            align-items: center;
            justify-content: center;
            color: rgba(255, 255, 255, 0.6);
            transition: var(--transition);
            font-size: 1.1rem;
        }

        .social-links a:hover {
            background: var(--primary);
            color: var(--white);
            transform: translateY(-3px);
        }

        .footer-links h4 {
            color: var(--white);
            font-size: 1rem;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .footer-links a {
            display: block;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.9rem;
            padding: 6px 0;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--secondary);
            padding-left: 8px;
        }

        .footer-bottom {
            padding-top: 30px;
            text-align: center;
            color: rgba(255, 255, 25<think>
</think>

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>美央创新科技工作室 | 创意设计 & 开发</title>
    <style>
        /* ========== 全局重置 & 变量 ========== */
        :root {
            --primary: #6c5ce7;
            --primary-dark: #5a4bd1;
            --secondary: #00cec9;
            --accent: #fd79a8;
            --dark: #2d3436;
            --light: #f5f6fa;
            --gray: #636e72;
            --white: #ffffff;
            --shadow: 0 10px 30px rgba(0,0,0,0.1);
            --shadow-hover: 0 20px 40px rgba(108,92,231,0.2);
            --radius: 16px;
            --transition: all 0.3s cubic-bezier(0.25,0.46,0.45,0.94);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; font-size: 16px; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
                "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif;
            color: var(--dark);
            background: var(--light);
            line-height: 1.6;
            overflow-x: hidden;
        }
        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }
        .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
        .section-title { text-align: center; margin-bottom: 60px; }
        .section-title h2 {
            font-size: 2.5rem; font-weight: 800; margin-bottom: 12px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
        }
        .section-title p { color: var(--gray); font-size: 1.1rem; max-width: 500px; margin: 0 auto; }
        .btn {
            display: inline-flex; align-items: center; gap: 8px;
            padding: 14px 32px; border-radius: 50px; font-size: 1rem; font-weight: 600;
            cursor: pointer; border: none; transition: var(--transition); overflow: hidden;
        }
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--white); box-shadow: 0 4px 15px rgba(108,92,231,0.4);
        }
        .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 8px 25px rgba(108,92,231,0.5); }
        .btn-outline { background: transparent; color: var(--white); border: 2px solid rgba(255,255,255,0.5); }
        .btn-outline:hover { background: var(--white); color: var(--primary); border-color: var(--white); transform: translateY(-3px); }

        /* ========== 导航栏 ========== */
        .navbar {
            position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
            padding: 20px 0; transition: var(--transition);
        }
        .navbar.scrolled {
            background: rgba(255,255,255,0.95); backdrop-filter: blur(20px);
            padding: 12px 0; box-shadow: 0 2px 20px rgba(0,0,0,0.08);
        }
        .navbar .container { display: flex; justify-content: space-between; align-items: center; }
        .logo { font-size: 1.5rem; font-weight: 800; color: var(--white); transition: var(--transition); }
        .navbar.scrolled .logo { color: var(--primary); }
        .logo span { color: var(--secondary); }
        .nav-links { display: flex; gap: 36px; align-items: center; }
        .nav-links a {
            color: rgba(255,255,255,0.85); font-weight: 500; transition: var(--transition);
            position: relative; font-size: 0.95rem;
        }
        .nav-links a::after {
            content: ''; position: absolute; bottom: -4px; left: 0; width: 0;
            height: 2px; background: var(--secondary); transition: var(--transition);
        }
        .nav-links a:hover::after { width: 100%; }
        .navbar.scrolled .nav-links a { color: var(--dark); }
        .navbar.scrolled .nav-links a:hover { color: var(--primary); }
        .nav-toggle { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 5px; }
        .nav-toggle span { width: 28px; height: 3px; background: var(--white); border-radius: 3px; transition: var(--transition); }
        .navbar.scrolled .nav-toggle span { background: var(--dark); }

        /* ========== Hero 区域 ========== */
        .hero {
            min-height: 100vh; display: flex; align-items: center;
            background: linear-gradient(135deg, #2d3436 0%, #6c5ce7 50%, #00cec9 100%);
            position: relative; overflow: hidden;
        }
        .hero::before {
            content: ''; position: absolute; width: 600px; height: 600px;
            background: radial-gradient(circle, rgba(253,121,168,0.3), transparent 70%);
            top: -100px; right: -100px; border-radius: 50%; animation: float 6s ease-in-out infinite;
        }
        .hero::after {
            content: ''; position: absolute; width: 400px; height: 400px;
            background: radial-gradient(circle, rgba(0,206,201,0.2), transparent 70%);
            bottom: -50px; left: -50px; border-radius: 50%; animation: float 8s ease-in-out infinite reverse;
        }
        @keyframes float { 0%,100%{ transform: translateY(0) scale(1); } 50%{ transform: translateY(-30px) scale(1.05); } }
        .hero-content { position: relative; z-index: 2; max-width: 700px; }
        .hero-badge {
            display: inline-flex; align-items: center; gap: 8px;
            background: rgba(255,255,255,0.15); backdrop-filter: blur(10px);
            padding: 8px 20px; border-radius: 50px; color: var(--white);
            font-size: 0.9rem; margin-bottom: 24px; border: 1px solid rgba(255,255,255,0.2);
        }
        .hero-badge .dot { width: 8px; height: 8px; background: var(--secondary); border-radius: 50%; animation: pulse 2s ease-in-out infinite; }
        @keyframes pulse { 0%,100%{ opacity:1; } 50%{ opacity:0.3; } }
        .hero h1 { font-size: 4rem; font-weight: 900; color: var(--white); line-height: 1.1; margin-bottom: 24px; }
        .hero h1 .highlight {
            background: linear-gradient(135deg, var(--secondary), var(--accent));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
        }
        .hero p { font-size: 1.2rem; color: rgba(255,255,255,0.8); margin-bottom: 40px; max-width: 520px; }
        .hero-buttons { display: flex; gap: 16px; flex-wrap: wrap; }
        .hero-stats {
            display: flex; gap: 48px; margin-top: 60px; padding-top: 40px;
            border-top: 1px solid rgba(255,255,255,0.15);
        }
        .stat h3 { font-size: 2rem; color: var(--white); font-weight: 800; }
        .stat p { font-size: 0.9rem; color: rgba(255,255,255,0.6); margin-bottom: 0; }
        .scroll-indicator {
            position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%);
            z-index: 2; display: flex; flex-direction: column; align-items: center;
            gap: 8px; color: rgba(255,255,255,0.5); font-size: 0.8rem;
            animation: bounce 2s ease-in-out infinite;
        }
        .scroll-indicator .mouse {
            width: 24px; height: 38px; border: 2px solid rgba(255,255,255,0.4);
            border-radius: 12px; position: relative;
        }
        .scroll-indicator .mouse::after {
            content: ''; position: absolute; width: 4px; height: 8px;
            background: rgba(255,255,255,0.6); border-radius: 2px; top: 6px;
            left: 50%; transform: translateX(-50%); animation: scrollDown 2s ease-in-out infinite;
        }
        @keyframes bounce { 0%,100%{ transform: translateX(-50%) translateY(0); } 50%{ transform: translateX(-50%) translateY(10px); } }
        @keyframes scrollDown { 0%{ opacity:1; top:6px; } 100%{ opacity:0; top:20px; } }

        /* ========== 服务区域 ========== */
        .services { padding: 120px 0; background: var(--white); }
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px,1fr)); gap: 30px; }
        .service-card {
            background: var(--light); border-radius: var(--radius); padding: 40px 30px;
            transition: var(--transition); position: relative; overflow: hidden; border: 1px solid transparent;
        }
        .service-card::before {
            content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            transform: scaleX(0); transition: var(--transition);
        }
        .service-card:hover { transform: translateY(-8px); box-shadow: var(--shadow-hover); border-color: rgba(108,92,231,0.1); background: var(--white); }
        .service-card:hover::before { transform: scaleX(1); }
        .service-icon {
            width: 64px; height: 64px; border-radius: 16px; display: flex;
            align-items: center; justify-content: center; font-size: 1.8rem; margin-bottom: 24px;
        }
        .service-card:nth-child(1) .service-icon { background: linear-gradient(135deg, rgba(108,92,231,0.15), rgba(108,92,231,0.05)); }
        .service-card:nth-child(2) .service-icon { background: linear-gradient(135deg, rgba(0,206,201,0.15), rgba(0,206,201,0.05)); }
        .service-card:nth-child(3) .service-icon { background: linear-gradient(135deg, rgba(253,121,168,0.15), rgba(253,121,168,0.05)); }
        .service-card:nth-child(4) .service-icon { background: linear-gradient(135deg, rgba(255,159,67,0.15), rgba(255,159,67,0.05)); }
        .service-card h3 { font-size: 1.3rem; font-weight: 700; margin-bottom: 12px; }
        .service-card p { color: var(--gray); font-size: 0.95rem; line-height: 1.7; }

        /* ========== 作品展示 ========== */
        .portfolio { padding: 120px 0; }
        .portfolio-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px,1fr)); gap: 30px; }
        .portfolio-item {
            border-radius: var(--radius); overflow: hidden; position: relative;
            cursor: pointer; box-shadow: var(--shadow); transition: var(--transition);
        }
        .portfolio-item:hover { transform: translateY(-8px); box-shadow: var(--shadow-hover); }
        .portfolio-img {
            width: 100%; height: 280px; display: block; transition: var(--transition);
        }
        .portfolio-item:nth-child(1) .portfolio-img { background: linear-gradient(135deg, #6c5ce7, #a29bfe); }
        .portfolio-item:nth-child(2) .portfolio-img { background: linear-gradient(135deg, #00cec9, #81ecec); }
        .portfolio-item:nth-child(3) .portfolio-img { background: linear-gradient(135deg, #fd79a8, #fab1a0); }
        .portfolio-img .img-placeholder {
            width: 100%; height: 100%; display: flex; align-items: center;
            justify-content: center; font-size: 4rem; color: rgba(255,255,255,0.8);
        }
        .portfolio-overlay {
            position: absolute; bottom: 0; left: 0; right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 30px; transform: translateY(20px); opacity: 0; transition: var(--transition);
        }
        .portfolio-item:hover .portfolio-overlay { transform: translateY(0); opacity: 1; }
        .portfolio-overlay h3 { color: var(--white); font-size: 1.2rem; margin-bottom: 4px; }
        .portfolio-overlay p { color: rgba(255,255,255,0.7); font-size: 0.9rem; }
        .portfolio-item:hover .portfolio-img { transform: scale(1.05); }

        /* ========== 关于区域 ========== */
        .about { padding: 120px 0; background: var(--white); }
        .about-content { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
        .about-image { position: relative; }
        .about-image-main {
            width: 100%; height: 450px; background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: var(--radius); display: flex; align-items: center; justify-content: center;
            font-size: 6rem; position: relative; overflow: hidden;
        }
        .about-image-main::before {
            content: ''; position: absolute; width: 200px; height: 200px;
            background: rgba(255,255,255,0.1); border-radius: 50%; top: -50px; right: -50px;
        }
        .about-image-main::after {
            content: ''; position: absolute; width: 150px; height: 150px;
            background: rgba(255,255,255,0.08); border-radius: 50%; bottom: -30px; left: -30px;
        }
        .about-float-card {
            position: absolute; background: var(--white); border-radius: 12px; padding: 20px;
            box-shadow: var(--shadow); display: flex; align-items: center; gap: 12px;
            animation: float 4s ease-in-out infinite;
        }
        .about-float-card.card-1 { bottom: -20px; right: -20px; }
        .about-float-card.card-2 { top: -20px; left: -20px; animation-delay: 2s; }
        .about-float-card .icon {
            width: 44px; height: 44px; border-radius: 10px; display: flex;
            align-items: center; justify-content: center; font-size: 1.2rem;
            background: linear-gradient(135deg, rgba(108,92,231,0.15), rgba(108,92,231,0.05));
        }
        .about-float-card .info h4 { font-size: 1.1rem; font-weight: 700; }
        .about-float-card .info p { font-size: 0.8rem; color: var(--gray); }
        .about-text h2 { font-size: 2.5rem; font-weight: 800; margin-bottom: 20px; line-height: 1.2; }
        .about-text h2 span {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
        }
        .about-text > p { color: var(--gray); margin-bottom: 30px; font-size: 1.05rem; }
        .about-features { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 36px; }
        .about-feature { display: flex; align-items: center; gap: 10px; }
        .about-feature .check {
            width: 24px; height: 24px; background: linear-gradient(135deg, var(--secondary), #00b894);
            border-radius: 50%; display: flex; align-items: center; justify-content: center;
            color: var(--white); font-size: 0.75rem; flex-shrink: 0;
        }
        .about-feature span { font-weight: 500; font-size: 0.95rem; }

        /* ========== 评价区域 ========== */
        .testimonials {
            padding: 120px 0; background: linear-gradient(135deg, #2d3436, #6c5ce7);
            position: relative; overflow: hidden;
        }
        .testimonials .section-title h2 {
            background: linear-gradient(135deg, var(--secondary), var(--white));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
        }
        .testimonials .section-title p { color: rgba(255,255,255,0.6); }
        .testimonials-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px,1fr)); gap: 30px; }
        .testimonial-card {
            background: rgba(255,255,255,0.08); backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.1); border-radius: var(--radius);
            padding: 36px; transition: var(--transition);
        }
        .testimonial-card:hover { background: rgba(255,255,255,0.12); transform: translateY(-5px); }
        .stars { color: #f1c40f; font-size: 1rem; margin-bottom: 16px; letter-spacing: 2px; }
        .testimonial-card blockquote { color: rgba(255,255,255,0.85); font-size: 1rem; line-height: 1.8; margin-bottom: 24px; font-style: italic; }
        .testimonial-author { display: flex; align-items: center; gap: 12px; }
        .testimonial-avatar {
            width: 48px; height: 48px; border-radius: 50%; display: flex;
            align-items: center; justify-content: center; font-size: 1.2rem;
            font-weight: 700; color: var(--white);
        }
        .testimonial-card:nth-child(1) .testimonial-avatar { background: linear-gradient(135deg, var(--secondary), #00b894); }
        .testimonial-card:nth-child(2) .testimonial-avatar { background: linear-gradient(135deg, var(--accent), #e84393); }
        .testimonial-card:nth-child(3) .testimonial-avatar { background: linear-gradient(135deg, #fdcb6e, #f39c12); }
        .testimonial-author-info h4 { color: var(--white); font-size: 0.95rem; font-weight: 600; }
        .testimonial-author-info p { color: rgba(255,255,255,0.5); font-size: 0.85rem; }

        /* ========== 联系区域 ========== */
        .contact { padding: 120px 0; background: var(--white); }
        .contact-wrapper { display: grid; grid-template-columns: 1fr 1.2fr; gap: 60px; align-items: start; }
        .contact-info h3 { font-size: 1.8rem; font-weight: 700; margin-bottom: 16px; }
        .contact-info > p { color: var(--gray); margin-bottom: 36px; }
        .contact-details { display: flex; flex-direction: column; gap: 24px; }
        .contact-item { display: flex; align-items: center; gap: 16px; }
        .contact-item-icon {
            width: 52px; height: 52px; border-radius: 14px; display: flex;
            align-items: center; justify-content: center; font-size: 1.3rem;
            background: linear-gradient(135deg, rgba(108,92,231,0.1), rgba(108,92,231,0.05)); flex-shrink: 0;
        }
        .contact-item-text h4 { font-size: 0.85rem; color: var(--gray); font-weight: 500; margin-bottom: 2px; }
        .contact-item-text p { font-weight: 600; font-size: 1rem; }
        .contact-form { background: var(--light); border-radius: var(--radius); padding: 40px; }
        .form-group { margin-bottom: 20px; }
        .form-group label { display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 8px; color: var(--dark); }
        .form-group input, .form-group textarea {
            width: 100%; padding: 14px 18px; border: 2px solid transparent; border-radius: 12px;
            font-size: 1rem; font-family: inherit; background: var(--white);
            transition: var(--transition); color: var(--dark);
        }
        .form-group input:focus, .form-group textarea:focus {
            outline: none; border-color: var(--primary); box-shadow: 0 0 0 4px rgba(108,92,231,0.1);
        }
        .form-group textarea { height: 130px; resize: vertical; }
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .contact-form .btn { width: 100%; justify-content: center; padding: 16px; font-size: 1.05rem; }

        /* ========== 页脚 ========== */
        .footer { background: var(--dark); padding: 60px 0 30px; }
        .footer-content {
            display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 40px;
            padding-bottom: 40px; border-bottom: 1px solid rgba(255,255,255,0.1);
        }
        .footer-brand .logo { margin-bottom: 16px; display: inline-block; }
        .footer-brand p { color: rgba(255,255,255,0.5); font-size: 0.9rem; line-height: 1.7; margin-bottom: 20px; }
        .social-links { display: flex; gap: 12px; }
        .social-links a {
            width: 40px; height: 40px; border-radius: 10px; background: rgba(255,255,255,0.08);
            display: flex; align-items: center; justify-content: center; color: rgba(255,255,255,0.6);
            transition: var(--transition); font-size: 1.1rem;
        }
        .social-links a:hover { background: var(--primary); color: var(--white); transform: translateY(-3px); }
        .footer-links h4 { color: var(--white); font-size: 1rem; font-weight: 600; margin-bottom: 20px; }
        .footer-links a { display: block; color: rgba(255,255,255,0.5); font-size: 0.9rem; padding: 6px 0; transition: var(--transition); }
        .footer-links a:hover { color: var(--secondary); padding-left: 8px; }
        .footer-bottom { padding-top: 30px; text-align: center; color: rgba(255,255,255,0.35); font-size: 0.85rem; }

        /* ========== 动画工具类 ========== */
        .fade-up {
            opacity: 0; transform: translateY(40px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }
        .fade-up.visible { opacity: 1; transform: translateY(0); }

        /* ========== Toast 提示 ========== */
        .toast {
            position: fixed; bottom: 30px; right: 30px; background: var(--dark);
            color: var(--white); padding: 16px 28px; border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2); transform: translateY(100px);
            opacity: 0; transition: var(--transition); z-index: 9999;
            display: flex; align-items: center; gap: 10px; font-weight: 500;
        }
        .toast.show { transform: translateY(0); opacity: 1; }
        .toast .icon { font-size: 1.2rem; }

        /* ========== 响应式设计 ========== */
        @media (max-width: 992px) {
            .hero h1 { font-size: 3rem; }
            .about-content { grid-template-columns: 1fr; gap: 40px; }
            .contact-wrapper { grid-template-columns: 1fr; }
            .footer-content { grid-template-columns: 1fr 1fr; }
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed; top: 0; right: -100%; width: 280px; height: 100vh;
                background: var(--white); flex-direction: column; justify-content: center;
                gap: 24px; box-shadow: -10px 0 30px rgba(0,0,0,0.1); transition: var(--transition);
                z-index: 1001;
            }
            .nav-links.active { right: 0; }
            .nav-links a { color: var(--dark) !important; font-size: 1.1rem; }
            .nav-toggle { display: flex; z-index: 1002; }
            .nav-toggle.active span:nth-child(1) { transform: rotate(45deg) translate(5px, 5px); }
            .nav-toggle.active span:nth-child(2) { opacity: 0; }
            .nav-toggle.active span:nth-child(3) { transform: rotate(-45deg) translate(7px, -6px); }
            .hero h1 { font-size: 2.4rem; }
            .hero-stats { gap: 24px; flex-wrap: wrap; }
            .hero p { font-size: 1rem; }
            .section-title h2 { font-size: 2rem; }
            .portfolio-grid { grid-template-columns: 1fr; }
            .about-features { grid-template-columns: 1fr; }
            .form-row { grid-template-columns: 1fr; }
            .footer-content { grid-template-columns: 1fr; }
            .about-float-card { display: none; }
        }
    </style>
</head>
<body>

    <!-- 导航栏 -->
    <nav class="navbar" id="navbar">
        <div class="container">
            <a href="#" class="logo">美央<span>工作室</span></a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">首页</a></li>
                <li><a href="#services">服务</a></li>
                <li><a href="#portfolio">作品</a></li>
                <li><a href="#about">关于</a></li>
                <li><a href="#contact">联系</a></li>
            </ul>
            <div class="nav-toggle" id="navToggle" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </div>
    </nav>

    <!-- Hero 区域 -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <div class="hero-badge">
                    <span class="dot"></span>
                    正在接受新项目委托
                </div>
                <h1>我们用创意<br>打造<span class="highlight">数字体验</span></h1>
                <p>专注于品牌设计、网站开发与应用构建。将您的愿景转化为令人惊叹的数字产品。</p>
                <div class="hero-buttons">
                    <a href="#contact" class="btn btn-primary">🚀 开始项目</a>
                    <a href="#portfolio" class="btn btn-outline">查看作品</a>
                </div>
                <div class="hero-stats">
                    <div class="stat"><h3>200+</h3><p>完成项目</p></div>
                    <div class="stat"><h3>50+</h3><p>合作客户</p></div>
                    <div class="stat"><h3>8年</h3><p>行业经验</p></div>
                </div>
            </div>
        </div>
        <div class="scroll-indicator">
            <div class="mouse"></div>
            <span>向下滚动</span>
        </div>
    </section>

    <!-- 服务区域 -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title fade-up">
                <h2>我们的服务</h2>
                <p>提供全方位的数字解决方案，助力您的业务增长</p>
            </div>
            <div class="services-grid">
                <div class="service-card fade-up">
                    <div class="service-icon">🎨</div>
                    <h3>UI/UX 设计</h3>
                    <p>以用户为中心的界面设计，打造直觉流畅、视觉精美的交互体验，提升产品吸引力。</p>
                </div>
                <div class="service-card fade-up">
                    <div class="service-icon">💻</div>
                    <h3>软件开发</h3>
                    <p>采用最新技术栈构建高性能响应式软件，确保跨设备一致性与卓越的用户体验。</p>
                </div>
                <div class="service-card fade-up">
                    <div class="service-icon">📱</div>
                    <h3>移动应用</h3>
                    <p>原生与跨平台应用开发，覆盖 iOS 和 Android 系统，让您的服务触达每一位用户。</p>
                </div>
                <div class="service-card fade-up">
                    <div class="service-icon">📈</div>
                    <h3>数字营销</h3>
                    <p>SEO 优化、内容策略与社交媒体运营，帮助您建立品牌影响力并实现业务增长。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 作品展示 -->
    <section class="portfolio" id="portfolio">
        <div class="container">
            <div class="section-title fade-up">
                <h2>精选作品</h2>
                <p>每一个项目都是我们用心打磨的创意之作</p>
            </div>
            <div class="portfolio-grid">
                <div class="portfolio-item fade-up">
                    <div class="portfolio-img">
                        <div class="img-placeholder">🏪</div>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>智能电商平台</h3>
                        <p>电商设计 · 全栈开发</p>
                    </div>
                </div>
                <div class="portfolio-item fade-up">
                    <div class="portfolio-img">
                        <div class="img-placeholder">🏦</div>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>金融科技仪表盘</h3>
                        <p>数据可视化 · UI设计</p>
                    </div>
                </div>
                <div class="portfolio-item fade-up">
                    <div class="portfolio-img">
                        <div class="img-placeholder">🎓</div>
                    </div>
                    <div class="portfolio-overlay">
                        <h3>在线教育平台</h3>
                        <p>移动应用 · 全栈开发</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 关于区域 -->
    <section class="about" id="about">
        <div class="container">
            <div class="about-content">
                <div class="about-image fade-up">
                    <div class="about-image-main">🌟</div>
                    <div class="about-float-card card-1">
                        <div class="icon">🏆</div>
                        <div class="info"><h4>50+</h4><p>设计大奖</p></div>
                    </div>
                    <div class="about-float-card card-2">
                        <div class="icon">⭐</div>
                        <div class="info"><h4>4.9/5</h4><p>客户评分</p></div>
                    </div>
                </div>
                <div class="about-text fade-up">
                    <h2>为什么选择<span>美央创新科技工作室</span>？</h2>
                    <p>我们是一支充满激情的设计开发团队，致力于为全球客户提供卓越的数字创意服务。我们相信好的设计不仅仅是美观，更能驱动商业价值。</p>
                    <div class="about-features">
                        <div class="about-feature"><div class="check">✓</div><span>专业创意团队</span></div>
                        <div class="about-feature"><div class="check">✓</div><span>前沿技术应用</span></div>
                        <div class="about-feature"><div class="check">✓</div><span>敏捷开发流程</span></div>
                        <div class="about-feature"><div class="check">✓</div><span>7×24 技术支持</span></div>
                        <div class="about-feature"><div class="check">✓</div><span>数据驱动设计</span></div>
                        <div class="about-feature"><div class="check">✓</div><span>100% 按时交付</span></div>
                    </div>
                    <a href="#contact" class="btn btn-primary">💬 了解更多</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 客户评价 -->
    <section class="testimonials">
        <div class="container">
            <div class="section-title fade-up">
                <h2>客户评价</h2>
                <p>听听我们的合作伙伴怎么说</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card fade-up">
                    <div class="stars">★★★★★</div>
                    <blockquote>"美央团队的专业程度令人印象深刻。他们不仅交付了出色的产品，还在整个过程中提供了极具价值的建议。"</blockquote>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">刘</div>
                        <div class="testimonial-author-info"><h4>刘雨欣</h4><p>科技创新公司 CEO</p></div>
                    </div>
                </div>
                <div class="testimonial-card fade-up">
                    <div class="stars">★★★★★</div>
                    <blockquote>"从概念到上线仅用了六周时间，网站性能超出预期。用户反馈极佳，转化率提升了 40%。强烈推荐！"</blockquote>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">李</div>
                        <div class="testimonial-author-info"><h4>李思明</h4><p>电商平台运营总监</p></div>
                    </div>
                </div>
                <div class="testimonial-card fade-up">
                    <div class="stars">★★★★★</div>
                    <blockquote>"合作三年来，美央创新科技团队始终保持着高水准的创意和执行力。他们是我们最信赖的技术合作伙伴。"</blockquote>
                    <div class="testimonial-author">
                        <div class="testimonial-avatar">王</div>
                        <div class="testimonial-author-info"><h4>王建国</h4><p>教育集团董事长</p></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 联系区域 -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title fade-up">
                <h2>联系我们</h2>
                <p>有项目想法？让我们一起实现它</p>
            </div>
            <div class="contact-wrapper">
                <div class="contact-info fade-up">
                    <h3>开始您的项目</h3>
                    <p>填写表单或通过以下方式直接联系我们，我们将在 24 小时内回复您。</p>
                    <div class="contact-details">
                        <div class="contact-item">
                            <div class="contact-item-icon">📧</div>
                            <div class="contact-item-text"><h4>电子邮箱</h4><p>2100314080@qq.com</p></div>
                        </div>
                        <div class="contact-item">
                            <div class="contact-item-icon">📞</div>
                            <div class="contact-item-text"><h4>联系电话</h4><p>+13202064229</p></div>
                        </div>
                        <div class="contact-item">
                            <div class="contact-item-icon">📍</div>
                            <div class="contact-item-text"><h4>工作室地址</h4><p>广东省广州市黄埔区保盈大道6号</p></div>
                        </div>
                    </div>
                </div>
                <form class="contact-form fade-up" id="contactForm" onsubmit="handleSubmit(event)">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="name">姓名</label>
                            <input type="text" id="name" placeholder="您的姓名" required>
                        </div>
                        <div class="form-group">
                            <label for="email">邮箱</label>
                            <input type="email" id="email" placeholder="your@email.com" required>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="subject">主题</label>
                        <input type="text" id="subject" placeholder="项目咨询">
                    </div>
                    <div class="form-group">
                        <label for="message">留言内容</label>
                        <textarea id="message" placeholder="请描述您的项目需求..." required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary">📨 发送消息</button>
                </form>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <a href="#" class="logo">美央<span>工作室</span></a>
                    <p>专注于创意设计与技术开发，用数字力量赋能品牌成长，让每一个创意都闪耀光芒。</p>
                    <div class="social-links">
                        <a href="#" title="微信">💬</a>
                        <a href="#" title="微博">📢</a>
                        <a href="#" title="GitHub">🐙</a>
                        <a href="#" title="Dribbble">🏀</a>
                    </div>
                </div>
                <div class="footer-links">
                    <h4>服务</h4>
                    <a href="#">UI/UX 设计</a>
                    <a href="#">软件开发</a>
                    <a href="#">移动应用</a>
                    <a href="#">数字营销</a>
                </div>
                <div class="footer-links">
                    <h4>公司</h4>
                    <a href="#">关于我们</a>
                    <a href="#">团队介绍</a>
                    <a href="#">加入我们</a>
                    <a href="#">新闻动态</a>
                </div>
                <div class="footer-links">
                    <h4>支持</h4>
                    <a href="#">帮助中心</a>
                    <a href="#">隐私政策</a>
                    <a href="#">服务条款</a>
                    <a href="#">联系我们</a>
                </div>
            </div>
            <div class="footer-bottom">
                <p>© 2024 美央创新工作室 StarDesign. All Rights Reserved. 用 ❤️ 打造</p>
            </div>
        </div>
    </footer>

    <!-- Toast 提示 -->
    <div class="toast" id="toast"><span class="icon">✅</span><span id="toastMsg">消息已发送！</span></div>

    <script>
        // ===== 导航栏滚动效果 =====
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            navbar.classList.toggle('scrolled', window.scrollY > 50);
        });

        // ===== 移动端菜单切换 =====
        function toggleMenu() {
            const navLinks = document.getElementById('navLinks');
            const navToggle = document.getElementById('navToggle');
            navLinks.classList.toggle('active');
            navToggle.classList.toggle('active');
        }

        // 点击导航链接后关闭菜单
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                document.getElementById('navLinks').classList.remove('active');
                document.getElementById('navToggle').classList.remove('active');
            });
        });

        // ===== 滚动动画 (Intersection Observer) =====
        const observerOptions = { threshold: 0.15, rootMargin: '0px 0px -50px 0px' };
        const observer = new IntersectionObserver((entries) => {
            entries.forEach((entry, index) => {
                if (entry.isIntersecting) {
                    setTimeout(() => entry.target.classList.add('visible'), index * 100);
                    observer.unobserve(entry.target);
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

        // ===== 表单提交处理 =====
        function handleSubmit(e) {
            e.preventDefault();
            const form = e.target;
            const name = document.getElementById('name').value;

            // 显示成功提示
            showToast(`感谢 ${name}！您的消息已成功发送 🎉`);
            form.reset();
        }

        // ===== Toast 提示 =====
        function showToast(message) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toastMsg');
            toastMsg.textContent = message;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 3500);
        }

        // ===== 数字动画 (Hero 区域) =====
        function animateNumbers() {
            document.querySelectorAll('.stat h3').forEach(el => {
                const text = el.textContent;
                const match = text.match(/(\d+)/);
                if (!match) return;
                const target = parseInt(match[1]);
                const suffix = text.replace(match[1], '');
                let current = 0;
                const step = Math.ceil(target / 60);
                const timer = setInterval(() => {
                    current += step;
                    if (current >= target) {
                        current = target;
                        clearInterval(timer);
                    }
                    el.textContent = current + suffix;
                }, 25);
            });
        }

        // 页面加载后启动数字动画
        const heroObserver = new IntersectionObserver((entries) => {
            if (entries[0].isIntersecting) {
                animateNumbers();
                heroObserver.disconnect();
            }
        });
        heroObserver.observe(document.querySelector('.hero-stats'));

        // ===== 平滑锚点滚动 (兼容) =====
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html>
