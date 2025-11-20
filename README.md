<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Adventure Quest Tours by Oussama Ramli: Professional adventure tourism across Spain. Explore stunning natural landscapes, guided tours, and eco-friendly experiences for students.">
    <meta name="keywords" content="adventure tourism, Spain, Oussama Ramli, natural landscapes, rafting, hiking, market segmentation">
    <title>Adventure Quest Tours by Oussama Ramli - Discover Spain's Beauty</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Arial:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Arial', sans-serif;
            font-size: 14pt;
            line-height: 1.6;
            background-color: #f8f9fa;
            color: #333;
        }
        .hero-carousel img {
            height: 70vh;
            object-fit: cover;
        }
        .hero-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-align: center;
        }
        .section {
            padding: 40px 0;
            background-color: white;
            margin: 20px 0;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .accordion-button {
            background-color: #28a745;
            color: white;
            font-weight: bold;
        }
        .accordion-button:not(.collapsed) {
            background-color: #218838;
        }
        img {
            max-width: 100%;
            height: auto;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            margin: 20px 0;
        }
        footer {
            background-color: #343a40;
            color: white;
            padding: 30px 0;
            text-align: center;
        }
        .lang-content {
            display: none;
        }
        .lang-content.active {
            display: block;
        }
        .rtl {
            direction: rtl;
            text-align: right;
        }
        .lang-selector {
            text-align: center;
            margin: 20px 0;
        }
        .reviews {
            background-color: #e9ecef;
            padding: 20px;
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="lang-selector">
        <button class="btn btn-outline-success" onclick="switchLang('en')">English</button>
        <button class="btn btn-outline-success" onclick="switchLang('es')">Español</button>
        <button class="btn btn-outline-success" onclick="switchLang('ar')">العربية</button>
        <button class="btn btn-outline-success" onclick="switchLang('fr')">Français</button>
    </div>

    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="#">Adventure Quest Tours</a>
            <div class="lang-content active" id="en-nav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#company">Company</a></li>
                    <li class="nav-item"><a class="nav-link" href="#segments">Segments</a></li>
                    <li class="nav-item"><a class="nav-link" href="#bases">Bases</a></li>
                    <li class="nav-item"><a class="nav-link" href="#criteria">Criteria</a></li>
                    <li class="nav-item"><a class="nav-link" href="#products">Products</a></li>
                    <li class="nav-item"><a class="nav-link" href="#strategy">Strategy</a></li>
                    <li class="nav-item"><a class="nav-link" href="#reviews">Reviews</a></li>
                </ul>
            </div>
            <div class="lang-content" id="es-nav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#company">Empresa</a></li>
                    <li class="nav-item"><a class="nav-link" href="#segments">Segmentos</a></li>
                    <li class="nav-item"><a class="nav-link" href="#bases">Bases</a></li>
                    <li class="nav-item"><a class="nav-link" href="#criteria">Criterios</a></li>
                    <li class="nav-item"><a class="nav-link" href="#products">Productos</a></li>
                    <li class="nav-item"><a class="nav-link" href="#strategy">Estrategia</a></li>
                    <li class="nav-item"><a class="nav-link" href="#reviews">Reseñas</a></li>
                </ul>
            </div>
            <div class="lang-content rtl" id="ar-nav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#company">الشركة</a></li>
                    <li class="nav-item"><a class="nav-link" href="#segments">الشرائح</a></li>
                    <li class="nav-item"><a class="nav-link" href="#bases">الأسس</a></li>
                    <li class="nav-item"><a class="nav-link" href="#criteria">المعايير</a></li>
                    <li class="nav-item"><a class="nav-link" href="#products">المنتجات</a></li>
                    <li class="nav-item"><a class="nav-link" href="#strategy">الاستراتيجية</a></li>
                    <li class="nav-item"><a class="nav-link" href="#reviews">التقييمات</a></li>
                </ul>
            </div>
            <div class="lang-content" id="fr-nav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#company">Entreprise</a></li>
                    <li class="nav-item"><a class="nav-link" href="#segments">Segments</a></li>
                    <li class="nav-item"><a class="nav-link" href="#bases">Bases</a></li>
                    <li class="nav-item"><a class="nav-link" href="#criteria">Critères</a></li>
                    <li class="nav-item"><a class="nav-link" href="#products">Produits</a></li>
                    <li class="nav-item"><a class="nav-link" href="#strategy">Stratégie</a></li>
                    <li class="nav-item"><a class="nav-link" href="#reviews">Avis</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <section class="hero">
        <div id="heroCarousel" class="carousel slide" data-bs-ride="carousel">
            <div class="carousel-inner">
                <div class="carousel-item active">
                    <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1200" alt="Sierra Nevada mountains in Spain">
                    <div class="hero-overlay">
                        <div class="lang-content active" id="en-hero">
                            <h1>Adventure Quest Tours by Oussama Ramli</h1>
                            <p>I'm so excited to share Spain's beautiful nature with you! Let's explore together and make memories that touch your heart.</p>
                            <a href="https://wa.me/34602477584" class="btn btn-light" target="_blank">Contact on WhatsApp</a>
                        </div>
                        <div class="lang-content" id="es-hero">
                            <h1>Adventure Quest Tours por Oussama Ramli</h1>
                            <p>¡Estoy tan emocionado de compartir la hermosa naturaleza de España contigo! ¡Exploremos juntos y hagamos recuerdos que toquen tu corazón!</p>
                            <a href="https://wa.me/34602477584" class="btn btn-light" target="_blank">Contactar en WhatsApp</a>
                        </div>
                        <div class="lang-content rtl" id="ar-hero">
                            <h1>مغامرات كويست تورز بواسطة عثمان رملي</h1>
                            <p>أنا متحمس جدا لمشاركة الطبيعة الجميلة في إسبانيا معك! دعنا نستكشف معا ونصنع ذكريات تلمس قلبك.</p>
                            <a href="https://wa.me/34602477584" class="btn btn-light" target="_blank">اتصل على واتساب</a>
                        </div>
                        <div class="lang-content" id="fr-hero">
                            <h1>Adventure Quest Tours par Oussama Ramli</h1>
                            <p>Je suis si excité de partager la belle nature de l'Espagne avec vous ! Explorons ensemble et créons des souvenirs qui touchent votre cœur.</p>
                            <a href="https://wa.me/34602477584" class="btn btn-light" target="_blank">Contacter sur WhatsApp</a>
                        </div>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://images.unsplash.com/photo-1551632811-561732d1e306?w=1200" alt="Costa Brava beaches in Spain">
                    <div class="hero-overlay">
                        <div class="lang-content active" id="en-hero2">
                            <h1>Feel the Beauty of Spain's Coasts</h1>
                            <p>From sandy beaches to wild mountains, my heart beats for these adventures!</p>
                        </div>
                        <div class="lang-content" id="es-hero2">
                            <h1>Siente la Belleza de las Costas de España</h1>
                            <p>¡Desde playas de arena hasta montañas salvajes, mi corazón late por estas aventuras!</p>
                        </div>
                        <div class="lang-content rtl" id="ar-hero2">
                            <h1>شعر بالجمال في سواحل إسبانيا</h1>
                            <p>من الشواطئ الرملية إلى الجبال البرية، قلبي ينبض لهذه المغامرات!</p>
                        </div>
                        <div class="lang-content" id="fr-hero2">
                            <h1>Sentez la Beauté des Côtes de l'Espagne</h1>
                            <p>Des plages de sable aux montagnes sauvages, mon cœur bat pour ces aventures !</p>
                        </div>
                    </div>
                </div>
                <div class="carousel-item">
                    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=1200" alt="Pyrenees landscapes in Spain">
                    <div class="hero-overlay">
                        <div class="lang-content active" id="en-hero3">
                            <h1>Pyrenees Magic</h1>
                            <p>The views here make me so happy – come feel the thrill!</p>
                        </div>
                        <div class="lang-content" id="es-hero3">
                            <h1>Magia de los Pirineos</h1>
                            <p>¡Las vistas aquí me hacen tan feliz – ven a sentir la emoción!</p>
                        </div>
                        <div class="lang-content rtl" id="ar-hero3">
                            <h1>سحر البيرينيه</h1>
                            <p>المناظر هنا تجعلني سعيدا جدا – تعال لتشعر بالإثارة!</p>
                        </div>
                        <div class="lang-content" id="fr-hero3">
                            <h1>Magie des Pyrénées</h1>
                            <p>Les vues ici me rendent si heureux – venez sentir le frisson !</p>
                        </div>
                    </div>
                </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#heroCarousel" data-bs-slide="prev">
                <span class="carousel-control-prev-icon"></span>
            </button>
            <button class="carousel-control-next" type="button" data-bs-target="#heroCarousel" data-bs-slide="next">
                <span class="carousel-control-next-icon"></span>
            </button>
        </div>
    </section>

    <div class="container">
        <div class="accordion" id="taskAccordion">
            <div class="accordion-item">
                <h2 class="accordion-header" id="headingCompany">
                    <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#company" aria-expanded="true" aria-controls="company">
                        <span class="lang-content active" id="en-heading-company">About My Company</span>
                        <span class="lang-content" id="es-heading-company">Sobre Mi Empresa</span>
                        <span class="lang-content rtl" id="ar-heading-company">عن شركتي</span>
                        <span class="lang-content" id="fr-heading-company">À Propos de Mon Entreprise</span>
                    </button>
                </h2>
                <div id="company" class="accordion-collapse collapse show" aria-labelledby="headingCompany" data-bs-parent="#taskAccordion">
                    <div class="accordion-body section">
                        <img src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=600" alt="Natural landscapes in Spain">
                        <div class="lang-content active" id="en-company">
                            <p>Hello, students! I'm Oussama Ramli, and I'm so passionate about adventure tourism. My heart is full of joy when I think about helping tourists explore Spain's amazing nature. Adventure Quest Tours is my dream – we provide safe, fun trips that make you feel alive!</p>
                            <ul>
                                <li><strong>Location</strong>: All over Spain – from the snowy Sierra Nevada to the green Pyrenees. Spain's beauty makes me smile every day!</li>
                                <li><strong>Services</strong>: Guided hiking, rafting, climbing, and canyoning. Plus 24/7 help and custom plans. I want you to feel safe and excited!</li>
                                <li><strong>Characteristics</strong>: Eco-friendly, safe for all levels. I care deeply about protecting nature – it's my passion.</li>
                                <li><strong>Team</strong>: My 15 friendly guides, all trained in first aid. They love sharing Spain's wonders with you.</li>
                            </ul>
                            <p>This company helps adventure lovers, just like the task says. I'm thrilled to connect with you!</p>
                        </div>
                        <div class="lang-content" id="es-company">
                            <p>¡Hola, estudiantes! Soy Oussama Ramli, y estoy tan apasionado por el turismo de aventura. Mi corazón está lleno de alegría cuando pienso en ayudar a los turistas a explorar la increíble naturaleza de España. ¡Adventure Quest Tours es mi sueño – proporcionamos viajes seguros y divertidos que te hacen sentir vivo!</p>
                            <ul>
                                <li><strong>Ubicación</strong>: Por toda España – desde la nevada Sierra Nevada hasta los verdes Pirineos. ¡La belleza de España me hace sonreír todos los días!</li>
                                <li><strong>Servicios</strong>: Senderismo guiado, rafting, escalada y cañonismo. Más ayuda 24/7 y planes personalizados. ¡Quiero que te sientas seguro y emocionado!</li>
                                <li><strong>Características</strong>: Ecológico, seguro para todos los niveles. Me importa profundamente proteger la naturaleza – ¡es mi pasión!</li>
                                <li><strong>Equipo</strong>: Mis 15 guías amigables, todos capacitados en primeros auxilios. Les encanta compartir las maravillas de España contigo.</li>
                            </ul>
                            <p>Esta empresa ayuda a los amantes de la aventura, justo como dice la tarea. ¡Estoy emocionado de conectarme contigo!</p>
                        </div>
                        <div class="lang-content rtl" id="ar-company">
                            <p>مرحبا، الطلاب! أنا عثمان رملي، وأنا متح
