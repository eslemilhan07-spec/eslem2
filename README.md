# eslem2
web sitem
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eslem İlhan | Sosyal Hizmet, Erasmus & Günlük Blog</title>
    <style>
        :root {
            --vibrant-blue: #0077ff;
            --cyan: #00d2ff;
            --purple: #7928ca;
            --coral: #ff4d6d;
            --amber: #ff9e00;
            --bg-light: #f4f8ff;
            --text-dark: #1e293b;
            --text-muted: #475569;
            --white: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
            background-size: 24px 24px;
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Canlı Gradyan Üst Menü */
        header {
            background: linear-gradient(135deg, var(--vibrant-blue), var(--purple), var(--cyan));
            background-size: 200% 200%;
            animation: gradientFlow 8s ease infinite;
            color: var(--white);
            padding: 1.5rem 2rem;
            box-shadow: 0 6px 20px rgba(0, 119, 255, 0.25);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        @keyframes gradientFlow {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .nav-container {
            max-width: 1050px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo h1 {
            font-size: 1.6rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .logo p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* Dil Değiştirme Butonu */
        .lang-btn {
            background-color: var(--white);
            color: var(--vibrant-blue);
            border: none;
            padding: 0.65rem 1.3rem;
            border-radius: 30px;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .lang-btn:hover {
            transform: scale(1.07);
            background-color: #fff0f5;
            color: var(--purple);
        }

        /* Tanıtım ve İlgi Alanları */
        .hero {
            max-width: 1050px;
            margin: 2rem auto;
            padding: 2.2rem;
            background-color: var(--white);
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0, 119, 255, 0.08);
            border-bottom: 5px solid var(--cyan);
        }

        .hero h2 {
            background: linear-gradient(90deg, var(--vibrant-blue), var(--purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 1.8rem;
            margin-bottom: 0.6rem;
        }

        .tags-container {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
            margin-top: 1.2rem;
        }

        .hobby-tag {
            padding: 0.4rem 1rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 700;
            color: var(--white);
            box-shadow: 0 3px 8px rgba(0,0,0,0.1);
        }

        .tag-1 { background: linear-gradient(135deg, #0077ff, #00d2ff); }
        .tag-2 { background: linear-gradient(135deg, #79
