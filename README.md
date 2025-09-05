<!DOCTYPE html>
<html lang="tr">
<head>	
    <meta charset="UTF-8">	
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dubai Vize - Profesyonel Vize Danışmanlığı</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tailwindcss/2.2.19/tailwind.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/tailwindcss/2.2.19/tailwind.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        .gradient-bg { 
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 50%, #fbbf24 100%); 
        }
        .gold-text { color: #fbbf24; }
        .dubai-blue { background: linear-gradient(90deg, #1e40af, #3b82f6); }
        .admin-row.contacted { background-color: #ecfdf5; border-left: 4px solid #10b981; }
        .card-shadow { box-shadow: 0 10px 25px rgba(0,0,0,0.1); }
        .floating { animation: float 3s ease-in-out infinite; }
        @keyframes float { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-10px); } }
        .fade-in { opacity: 0; animation: fadeIn 1s forwards; }
        @keyframes fadeIn { to { opacity: 1; } }
        .section { min-height: 100vh; }
        .modal { backdrop-filter: blur(5px); }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Navigation -->
    <nav class="dubai-blue text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4">
            <div class="flex justify-between items-center py-4">
                <div class="flex items-center space-x-3">
                    <i class="fas fa-plane-departure text-2xl gold-text"></i>
                    <span class="text-2xl font-bold">Dubai<span class="gold-text">Vize</span></span>
                </div>
                <div class="hidden md:flex space-x-6">
                    <button onclick="switchToSection('home')" class="hover:text-yellow-300 transition">Ana Sayfa</button>
                    <button onclick="switchToSection('services')" class="hover:text-yellow-300 transition">Hizmetlerimiz</button>
                    <button onclick="switchToSection('about')" class="hover:text-yellow-300 transition">Hakkımızda</button>
                    <button onclick="switchToSection('contact')" class="hover:text-yellow-300 transition">İletişim</button>
                    <button onclick="switchToSection('application')" class="bg-yellow-500 px-4 py-2 rounded-full text-blue-900 font-semibold hover:bg-yellow-400 transition">Başvuru</button>
                </div>
                <button onclick="switchToSection('admin')" class="bg-gray-700 px-3 py-2 rounded text-sm hover:bg-gray-600 transition">
                    <i class="fas fa-user-shield"></i> Admin
                </button>
            </div>
        </div>
    </nav>

    <!-- Home Section -->
    <section id="home" class="section">
        <div class="gradient-bg text-white py-20">
            <div class="container mx-auto px-4 text-center">
                <div class="max-w-4xl mx-auto fade-in">
                    <h1 class="text-5xl font-bold mb-6 floating">Dubai Vizesi için Güvenilir Adresiniz</h1>
                    <p class="text-xl mb-8 opacity-90">Profesyonel vize danışmanlığı ile Dubai'ye seyahatinizi kolaylaştırın</p>
                    <div class="bg-white bg-opacity-20 backdrop-blur-sm rounded-lg p-6 mb-8 inline-block">
                        <div class="flex items-center justify-center space-x-4">
                            <i class="fas fa-dollar-sign text-3xl gold-text"></i>
                            <div>
                                <span class="text-4xl font-bold gold-text">115</span>
                                <span class="text-xl">USD</span>
                            </div>
                        </div>
                        <p class="mt-2 text-sm opacity-80">Tam hizmet vize danışmanlığı</p>
                    </div>
                    <br>
                    <button onclick="switchToSection('application')" class="bg-yellow-500 hover:bg-yellow-400 text-blue-900 font-bold py-4 px-8 rounded-full text-xl transition transform hover:scale-105">
                        <i class="fas fa-rocket mr-2"></i>Hemen Başvur
                    </button>
                </div>
            </div>
        </div>

        <div class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">Neden Bizi Seçmelisiniz?</h2>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="text-center card-shadow rounded-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-clock text-4xl text-blue-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Hızlı İşlem</h3>
                        <p class="text-gray-600">24 saat içinde başvurunuzu değerlendiriyoruz</p>
                    </div>
                    <div class="text-center card-shadow rounded-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-shield-alt text-4xl text-green-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">%100 Güvenli</h3>
                        <p class="text-gray-600">Bilgileriniz SSL ile korunmaktadır</p>
                    </div>
                    <div class="text-center card-shadow rounded-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-headset text-4xl text-purple-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">7/24 Destek</h3>
                        <p class="text-gray-600">Uzman ekibimiz her zaman yanınızda</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="section hidden">
        <div class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">Hizmetlerimiz</h2>
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div class="bg-white rounded-lg shadow-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-passport text-3xl text-blue-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-3">Dubai Vize İşlemleri</h3>
                        <p class="text-gray-600 mb-4">Tüm vize türleri için profesyonel danışmanlık</p>
                        <span class="text-yellow-600 font-bold text-lg">115 USD</span>
                        <br><br>
                        <button onclick="switchToSection('application')" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition">
                            Başvuru Yap
                        </button>
                    </div>
                    <div class="bg-white rounded-lg shadow-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-plane text-3xl text-green-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-3">Uçak Bileti Desteği</h3>
                        <p class="text-gray-600 mb-4">En uygun uçak biletlerini bulmanızda yardım</p>
                        <span class="text-green-600 font-bold">Ücretsiz Danışmanlık</span>
                    </div>
                    <div class="bg-white rounded-lg shadow-lg p-6 hover:transform hover:scale-105 transition">
                        <i class="fas fa-hotel text-3xl text-purple-600 mb-4"></i>
                        <h3 class="text-xl font-semibold mb-3">Otel Rezervasyonu</h3>
                        <p class="text-gray-600 mb-4">Dubai'de kalabileceğiniz en iyi oteller</p>
                        <span class="text-purple-600 font-bold">Komisyonsuz</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section hidden">
        <div class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <div class="max-w-4xl mx-auto text-center">
                    <h2 class="text-4xl font-bold mb-8 text-gray-800">Biz Kimiz?</h2>
                    <div class="grid md:grid-cols-2 gap-12 items-center">
                        <div>
                            <h3 class="text-2xl font-semibold mb-4 text-left">Deneyim ve Güven</h3>
                            <p class="text-gray-600 text-left mb-4">
                                5 yıldan fazla deneyimimizle binlerce kişinin Dubai hayalini gerçekleştirdik. 
                                Profesyonel ekibimiz, her başvuruyu özenle değerlendirerek size en iyi hizmeti sunar.
                            </p>
                            <div class="grid grid-cols-2 gap-4 text-left">
                                <div>
                                    <span class="text-3xl font-bold text-blue-600">5000+</span>
                                    <p class="text-sm text-gray-600">Başarılı Vize</p>
                                </div>
                                <div>
                                    <span class="text-3xl font-bold text-green-600">%98</span>
                                    <p class="text-sm text-gray-600">Başarı Oranı</p>
                                </div>
                            </div>
                            <button onclick="switchToSection('application')" class="mt-6 bg-gradient-to-r from-blue-600 to-purple-600 text-white px-6 py-3 rounded-lg hover:from-blue-700 hover:to-purple-700 transition">
                                Hemen Başvuru Yap
                            </button>
                        </div>
                        <div class="bg-gradient-to-br from-blue-500 to-purple-600 rounded-lg p-8 text-white">
                            <h4 class="text-xl font-semibold mb-4">Uzmanlık Alanlarımız</h4>
                            <ul class="text-left space-y-2">
                                <li><i class="fas fa-check mr-2"></i>Dubai Turistik Vize</li>
                                <li><i class="fas fa-check mr-2"></i>İş Vizesi Danışmanlığı</li>
                                <li><i class="fas fa-check mr-2"></i>Transit Vize</li>
                                <li><i class="fas fa-check mr-2"></i>Çoklu Giriş Vizesi</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section hidden">
        <div class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-4xl font-bold text-center mb-12 text-gray-800">İletişim</h2>
                <div class="grid md:grid-cols-2 gap-12">
                    <div>
                        <div class="bg-white rounded-lg shadow-lg p-8">
                            <h3 class="text-2xl font-semibold mb-6">İletişim Bilgileri</h3>
                            <div class="space-y-4">
                                <div class="flex items-center">
                                    <i class="fas fa-map-marker-alt text-blue-600 text-xl w-6"></i>
                                    <span class="ml-3">İstanbul, Türkiye</span>
                                </div>
                                <div class="flex items-center">
                                    <i class="fas fa-phone text-green-600 text-xl w-6"></i>
                                    <span class="ml-3">+90 555 123 4567</span>
                                </div>
                                <div class="flex items-center">
                                    <i class="fas fa-envelope text-purple-600 text-xl w-6"></i>
                                    <span class="ml-3">info@dubaivize.com</span>
                                </div>
                                <div class="flex items-center">
                                    <i class="fab fa-whatsapp text-green-500 text-xl w-6"></i>
                                    <span class="ml-3">WhatsApp: +90 555 123 4567</span>
                                </div>
                            </div>
                            <button onclick="switchToSection('application')" class="w-full mt-6 bg-yellow-500 text-blue-900 font-bold py-3 rounded-lg hover:bg-yellow-400 transition">
                                Vize Başvurusu Yap
                            </button>
                        </div>
                    </div>
                    <div>
                        <div class="bg-white rounded-lg shadow-lg p-8">
                            <h3 class="text-2xl font-semibold mb-6">Mesaj Gönder</h3>
                            <form id="contactForm">
                                <div class="mb-4">
                                    <input type="text" name="name" placeholder="Adınız" class="w-full p-3 border rounded-lg focus:outline-none focus:border-blue-500" required>
                                </div>
                                <div class="mb-4">
                                    <input type="email" name="email" placeholder="E-mail Adresiniz" class="w-full p-3 border rounded-lg focus:outline-none focus:border-blue-500" required>
                                </div>
                                <div class="mb-4">
                                    <textarea name="message" placeholder="Mesajınız" rows="4" class="w-full p-3 border rounded-lg focus:outline-none focus:border-blue-500" required></textarea>
                                </div>
                                <button type="submit" class="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 transition">
                                    <i class="fas fa-paper-plane mr-2"></i>Mesaj Gönder
                                </button>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Application Form Section -->
    <section id="application" class="section hidden">
        <div class="py-16 bg-gradient-to-br from-blue-50 to-yellow-50">
            <div class="container mx-auto px-4">
                <div class="max-w-2xl mx-auto">
                    <div class="text-center mb-8">
                        <h2 class="text-4xl font-bold text-gray-800 mb-4">Dubai Vize Başvurusu</h2>
                        <p class="text-gray-600">Formu doldurun, uzman danışmanımız sizinle iletişime geçsin</p>
                        <div class="bg-yellow-100 border-l-4 border-yellow-500 p-4 mt-4">
                            <p class="font-semibold text-yellow-800">
                                <i class="fas fa-dollar-sign mr-2"></i>Hizmet Bedeli: $115 USD
                            </p>
                        </div>
                    </div>
                    
                    <div class="bg-white rounded-xl shadow-lg p-8">
                        <form id="applicationForm">
                            <div class="grid md:grid-cols-2 gap-6">
                                <div>
                                    <label class="block text-gray-700 font-semibold mb-2">İsim *</label>
                                    <input type="text" name="firstName" required class="w-full p-3 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200">
                                </div>
                                <div>
                                    <label class="block text-gray-700 font-semibold mb-2">Soyisim *</label>
                                    <input type="text" name="lastName" required class="w-full p-3 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200">
                                </div>
                            </div>
                            
                            <div class="mt-6">
                                <label class="block text-gray-700 font-semibold mb-2">Telefon Numarası *</label>
                                <input type="tel" name="phone" required placeholder="+90 555 123 4567" class="w-full p-3 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200">
                            </div>
                            
                            <div class="mt-6">
                                <label class="block text-gray-700 font-semibold mb-2">E-mail Adresi *</label>
                                <input type="email" name="email" required class="w-full p-3 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200">
                            </div>
                            
                            <div class="mt-6">
                                <label class="block text-gray-700 font-semibold mb-3">Uçak Biletiniz Var mı? *</label>
                                <div class="flex space-x-6">
                                    <label class="flex items-center">
                                        <input type="radio" name="flightTicket" value="yes" required class="mr-2 w-4 h-4">
                                        <span>Evet</span>
                                    </label>
                                    <label class="flex items-center">
                                        <input type="radio" name="flightTicket" value="no" required class="mr-2 w-4 h-4">
                                        <span>Hayır</span>
                                    </label>
                                </div>
                            </div>
                            
                            <div class="mt-6">
                                <label class="block text-gray-700 font-semibold mb-3">Otel Rezervasyonunuz Var mı? *</label>
                                <div class="flex space-x-6">
                                    <label class="flex items-center">
                                        <input type="radio" name="hotelReservation" value="yes" required class="mr-2 w-4 h-4">
                                        <span>Evet</span>
                                    </label>
                                    <label class="flex items-center">
                                        <input type="radio" name="hotelReservation" value="no" required class="mr-2 w-4 h-4">
                                        <span>Hayır</span>
                                    </label>
                                </div>
                            </div>
                            
                            <button type="submit" class="w-full mt-8 bg-gradient-to-r from-blue-600 to-purple-600 text-white py-4 rounded-lg font-semibold text-lg hover:from-blue-700 hover:to-purple-700 transition transform hover:scale-105">
                                <i class="fas fa-paper-plane mr-2"></i>Danışmana Bağlan
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Admin Section -->
    <section id="admin" class="section hidden">
        <div class="py-8">
            <div class="container mx-auto px-4">
                <!-- Admin Login -->
                <div id="adminLogin" class="max-w-md mx-auto bg-white rounded-lg shadow-lg p-8">
                    <h2 class="text-2xl font-bold text-center mb-6 text-gray-800">
                        <i class="fas fa-user-shield mr-2"></i>Admin Girişi
                    </h2>
                    <form id="adminLoginForm">
                        <div class="mb-4">
                            <label class="block text-gray-700 font-semibold mb-2">Kullanıcı Adı</label>
                            <input type="text" name="username" value="admin" class="w-full p-3 border rounded-lg focus:outline-none focus:border-blue-500" required>
                        </div>
                        <div class="mb-6">
                            <label class="block text-gray-700 font-semibold mb-2">Şifre</label>
                            <input type="password" name="password" value="admin123" class="w-full p-3 border rounded-lg focus:outline-none focus:border-blue-500" required>
                        </div>
                        <button type="submit" class="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 transition">
                            <i class="fas fa-sign-in-alt mr-2"></i>Giriş Yap
                        </button>
                        <p class="text-sm text-gray-500 mt-4 text-center">Demo: admin / admin123</p>
                    </form>
                </div>

                <!-- Admin Dashboard -->
                <div id="adminDashboard" class="hidden">
                    <div class="flex justify-between items-center mb-6">
                        <h2 class="text-3xl font-bold text-gray-800">
                            <i class="fas fa-tachometer-alt mr-2"></i>Admin Paneli
                        </h2>
                        <button id="logoutBtn" class="bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700 transition">
                            <i class="fas fa-sign-out-alt mr-2"></i>Çıkış
                        </button>
                    </div>

                    <!-- Stats -->
                    <div class="grid md:grid-cols-4 gap-6 mb-8">
                        <div class="bg-blue-500 text-white rounded-lg p-6">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-blue-100">Toplam Başvuru</p>
                                    <p class="text-3xl font-bold" id="totalApplications">0</p>
                                </div>
                                <i class="fas fa-file-alt text-4xl text-blue-200"></i>
                            </div>
                        </div>
                        <div class="bg-green-500 text-white rounded-lg p-6">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-green-100">İletişime Geçilen</p>
                                    <p class="text-3xl font-bold" id="contactedApplications">0</p>
                                </div>
                                <i class="fas fa-phone text-4xl text-green-200"></i>
                            </div>
                        </div>
                        <div class="bg-yellow-500 text-white rounded-lg p-6">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-yellow-100">Bekleyen</p>
                                    <p class="text-3xl font-bold" id="pendingApplications">0</p>
                                </div>
                                <i class="fas fa-clock text-4xl text-yellow-200"></i>
                            </div>
                        </div>
                        <div class="bg-purple-500 text-white rounded-lg p-6">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="text-purple-100">Bu Ay</p>
                                    <p class="text-3xl font-bold" id="monthlyApplications">0</p>
                                </div>
                                <i class="fas fa-calendar text-4xl text-purple-200"></i>
                            </div>
                        </div>
                    </div>

                    <!-- Applications Table -->
                    <div class="bg-white rounded-lg shadow-lg overflow-hidden">
                        <div class="px-6 py-4 bg-gray-50 border-b">
                            <h3 class="text-lg font-semibold text-gray-800">Başvuru Listesi (Son başvurular üstte)</h3>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full">
                                <thead class="bg-gray-100">
                                    <tr>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tarih/Saat</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Ad Soyad</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Telefon</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Email</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Uçak</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Otel</th>
                                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">İletişim</th>
                                    </tr>
                                </thead>
                                <tbody id="applicationsTable" class="bg-white divide-y divide-gray-200">
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Success Modal -->
    <div id="successModal" class="modal fixed inset-0 bg-black bg-opacity-50 hidden items-center justify-center z-50">
        <div class="bg-white rounded-lg p-8 max-w-md w-full mx-4 transform transition-all duration-300">
            <div class="text-center">
                <div class="mx-auto flex items-center justify-center h-16 w-16 rounded-full bg-green-100 mb-4">
                    <i class="fas fa-check text-2xl text-green-600"></i>
                </div>
                <h3 class="text-2xl font-bold text-gray-800 mb-4">Başvurunuz Alındı!</h3>
                <p class="text-gray-600 mb-6">Uzman danışmanımız en kısa sürede sizinle iletişime geçecektir.</p>
                <p class="text-sm text-gray-500 mb-6">
                    <i class="fas fa-clock mr-1"></i>
                    Genellikle 2-4 saat içinde aranırsınız
                </p>
                <button id="closeModalBtn" class="bg-blue-600 text-white px-8 py-3 rounded-lg hover:bg-blue-700 transition">
                    <i class="fas fa-thumbs-up mr-2"></i>Teşekkürler
                </button>
            </div>
        </div>
    </div>

    <script>
        // Global variables
        let applications = [];
        let isAdminLoggedIn = false;

        // Initialize data
        function initData() {
            const stored = localStorage.getItem('dubaivize_applications');
            if (stored) {
                applications = JSON.parse(stored);
            } else {
                // Demo data
                applications = [
                    {
                        id: 1,
                        firstName: 'Ahmet',
                        lastName: 'Yılmaz',
                        phone: '+90 555 123 4567',
                        email: 'ahmet.yilmaz@email.com',
                        flightTicket: 'yes',
                        hotelReservation: 'no',
                        contacted: false,
                        createdAt: new Date().toLocaleString('tr-TR')
                    },
                    {
                        id: 2,
                        firstName: 'Fatma',
                        lastName: 'Demir',
                        phone: '+90 555 987 6543',
                        email: 'fatma.demir@email.com',
                        flightTicket: 'no',
                        hotelReservation: 'yes',
                        contacted: true,
                        createdAt: new Date(Date.now() - 3600000).toLocaleString('tr-TR')
                    }
                ];
                saveData();
            }
        }

        // Save data
        function saveData() {
            localStorage.setItem('dubaivize_applications', JSON.stringify(applications));
        }

        // Switch sections
        function switchToSection(sectionName) {
            console.log('Switching to section:', sectionName);
            
            // Hide all sections
            const sections = document.querySelectorAll('.section');
            sections.forEach(section => {
                section.classList.add('hidden');
            });
            
            // Show target section
            const targetSection = document.getElementById(sectionName);
            if (targetSection) {
                targetSection.classList.remove('hidden');
                window.scrollTo(0, 0);
                console.log('Section switched successfully');
            } else {
                console.error('Section not found:', sectionName);
            }
        }

        // Show success modal
        function showModal() {
            console.log('Showing modal');
            const modal = document.getElementById('successModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        // Hide modal
        function hideModal() {
            console.log('Hiding modal');
            const modal = document.getElementById('successModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Handle application form submission
        function handleApplicationSubmit(event) {
            event.preventDefault();
            console.log('Form submission started');

            const formData = new FormData(event.target);
            
            // Get form values
            const firstName = formData.get('firstName').trim();
            const lastName = formData.get('lastName').trim();
            const phone = formData.get('phone').trim();
            const email = formData.get('email').trim();
            const flightTicket = formData.get('flightTicket');
            const hotelReservation = formData.get('hotelReservation');

            console.log('Form data collected:', {
                firstName, lastName, phone, email, flightTicket, hotelReservation
            });

            // Validate
            if (!firstName || !lastName || !phone || !email || !flightTicket || !hotelReservation) {
                alert('Lütfen tüm alanları doldurunuz!');
                return;
            }

            // Email validation
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(email)) {
                alert('Lütfen geçerli bir email adresi giriniz!');
                return;
            }

            // Create application
            const application = {
                id: Date.now(),
                firstName,
                lastName,
                phone,
                email,
                flightTicket,
                hotelReservation,
                contacted: false,
                createdAt: new Date().toLocaleString('tr-TR')
            };

            console.log('New application created:', application);

            // Add to applications
            applications.unshift(application);
            saveData();

            // Reset form
            event.target.reset();

            // Show success modal
            showModal();
            
            console.log('Application submitted successfully');
        }

        // Handle admin login
        function handleAdminLogin(event) {
            event.preventDefault();
            console.log('Admin login attempt');

            const formData = new FormData(event.target);
            const username = formData.get('username').trim();
            const password = formData.get('password').trim();

            if (username === 'admin' && password === 'admin123') {
                console.log('Admin login successful');
                isAdminLoggedIn = true;
                
                document.getElementById('adminLogin').classList.add('hidden');
                document.getElementById('adminDashboard').classList.remove('hidden');
                
                loadAdminDashboard();
            } else {
                alert('Hatalı kullanıcı adı veya şifre!\n\nDoğru bilgiler:\nKullanıcı: admin\nŞifre: admin123');
            }
        }

        // Admin logout
        function handleAdminLogout() {
            console.log('Admin logout');
            isAdminLoggedIn = false;
            
            document.getElementById('adminDashboard').classList.add('hidden');
            document.getElementById('adminLogin').classList.remove('hidden');
        }

        // Load admin dashboard
        function loadAdminDashboard() {
            console.log('Loading admin dashboard');
            updateStats();
            loadApplicationsTable();
        }

        // Update statistics
        function updateStats() {
            const total = applications.length;
            const contacted = applications.filter(app => app.contacted).length;
            const pending = total - contacted;
            
            const now = new Date();
            const thisMonth = applications.filter(app => {
                const appDate = new Date(app.createdAt);
                return appDate.getMonth() === now.getMonth() && 
                       appDate.getFullYear() === now.getFullYear();
            }).length;

            document.getElementById('totalApplications').textContent = total;
            document.getElementById('contactedApplications').textContent = contacted;
            document.getElementById('pendingApplications').textContent = pending;
            document.getElementById('monthlyApplications').textContent = thisMonth;
        }

        // Load applications table
        function loadApplicationsTable() {
            const tableBody = document.getElementById('applicationsTable');
            tableBody.innerHTML = '';

            if (applications.length === 0) {
                tableBody.innerHTML = `
                    <tr>
                        <td colspan="7" class="px-6 py-8 text-center text-gray-500">
                            <i class="fas fa-inbox text-4xl mb-2"></i>
                            <p>Henüz başvuru bulunmamaktadır.</p>
                        </td>
                    </tr>
                `;
                return;
            }

            applications.forEach(app => {
                const row = document.createElement('tr');
                row.className = `admin-row ${app.contacted ? 'contacted' : ''} hover:bg-gray-50 transition`;
                
                row.innerHTML = `
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">${app.createdAt}</td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                        <i class="fas fa-user text-gray-400 mr-2"></i>
                        ${app.firstName} ${app.lastName}
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <a href="tel:${app.phone}" class="text-blue-600 hover:underline">
                            <i class="fas fa-phone text-gray-400 mr-2"></i>${app.phone}
                        </a>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <a href="mailto:${app.email}" class="text-blue-600 hover:underline">
                            <i class="fas fa-envelope text-gray-400 mr-2"></i>${app.email}
                        </a>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                            app.flightTicket === 'yes' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'
                        }">
                            <i class="fas ${app.flightTicket === 'yes' ? 'fa-check' : 'fa-times'} mr-1"></i>
                            ${app.flightTicket === 'yes' ? 'Evet' : 'Hayır'}
                        </span>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${
                            app.hotelReservation === 'yes' ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'
                        }">
                            <i class="fas ${app.hotelReservation === 'yes' ? 'fa-check' : 'fa-times'} mr-1"></i>
                            ${app.hotelReservation === 'yes' ? 'Evet' : 'Hayır'}
                        </span>
                    </td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <label class="inline-flex items-center cursor-pointer">
                            <input type="checkbox" ${app.contacted ? 'checked' : ''} 
                                   onchange="toggleContactStatus(${app.id})"
                                   class="form-checkbox h-4 w-4 text-blue-600 rounded">
                            <span class="ml-2 text-sm font-medium ${app.contacted ? 'text-green-600' : 'text-yellow-600'}">
                                <i class="fas ${app.contacted ? 'fa-phone-alt' : 'fa-clock'} mr-1"></i>
                                ${app.contacted ? 'İletişim Kuruldu' : 'Bekliyor'}
                            </span>
                        </label>
                    </td>
                `;
                
                tableBody.appendChild(row);
            });
        }

        // Toggle contact status
        function toggleContactStatus(appId) {
            const appIndex = applications.findIndex(app => app.id === appId);
            if (appIndex !== -1) {
                applications[appIndex].contacted = !applications[appIndex].contacted;
                saveData();
                loadAdminDashboard();
                console.log('Contact status toggled for application:', appId);
            }
        }

        // Handle contact form
        function handleContactSubmit(event) {
            event.preventDefault();
            alert('Mesajınız gönderildi! En kısa sürede dönüş yapacağız.');
            event.target.reset();
        }

        // Initialize when page loads
        document.addEventListener('DOMContentLoaded', function() {
            console.log('🚀 Dubai Vize System initializing...');
            
            // Initialize data
            initData();
            
            // Show home section
            switchToSection('home');
            
            // Attach event listeners
            const applicationForm = document.getElementById('applicationForm');
            if (applicationForm) {
                applicationForm.addEventListener('submit', handleApplicationSubmit);
                console.log('✅ Application form listener attached');
            }
            
            const adminLoginForm = document.getElementById('adminLoginForm');
            if (adminLoginForm) {
                adminLoginForm.addEventListener('submit', handleAdminLogin);
                console.log('✅ Admin login form listener attached');
            }
            
            const contactForm = document.getElementById('contactForm');
            if (contactForm) {
                contactForm.addEventListener('submit', handleContactSubmit);
                console.log('✅ Contact form listener attached');
            }
            
            const closeModalBtn = document.getElementById('closeModalBtn');
            if (closeModalBtn) {
                closeModalBtn.addEventListener('click', hideModal);
                console.log('✅ Modal close button listener attached');
            }
            
            const logoutBtn = document.getElementById('logoutBtn');
            if (logoutBtn) {
                logoutBtn.addEventListener('click', handleAdminLogout);
                console.log('✅ Logout button listener attached');
            }
            
            // Click outside modal to close
            const modal = document.getElementById('successModal');
            if (modal) {
                modal.addEventListener('click', function(e) {
                    if (e.target === modal) {
                        hideModal();
                    }
                });
            }
            
            console.log('✅ System ready! Applications:', applications.length);
        });

        // Make functions globally available
        window.switchToSection = switchToSection;
        window.toggleContactStatus = toggleContactStatus;
    </script>



