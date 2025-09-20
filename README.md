<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quantum Academy - Learn Cutting-Edge Technologies</title>
    <link rel="icon" type="image/x-icon" href="/static/favicon.ico">
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .hero-gradient {
            background: linear-gradient(135deg, #6e8efb 0%, #a777e3 100%);
        }
        .course-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .nav-link:hover {
            color: #a777e3;
        }
    </style>
</head>
<body class="font-sans antialiased">
    <!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-6 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-4">
                    <a href="#" class="flex items-center">
                        <div class="w-10 h-10 rounded-full bg-purple-600 flex items-center justify-center text-white font-bold">Q</div>
                        <span class="ml-2 text-xl font-bold text-gray-800">Quantum Academy</span>
                    </a>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#" class="nav-link text-gray-600 hover:text-purple-600 transition">Home</a>
                    <a href="#" class="nav-link text-gray-600 hover:text-purple-600 transition">Courses</a>
                    <a href="#" class="nav-link text-gray-600 hover:text-purple-600 transition">About</a>
                    <a href="#" class="nav-link text-gray-600 hover:text-purple-600 transition">Contact</a>
                </div>
                <div class="flex items-center space-x-4">
                    <a href="#" class="px-4 py-2 text-purple-600 border border-purple-600 rounded-md hover:bg-purple-600 hover:text-white transition">Login</a>
                    <a href="#" class="px-4 py-2 bg-purple-600 text-white rounded-md hover:bg-purple-700 transition">Register</a>
                    <button class="md:hidden text-gray-600 focus:outline-none">
                        <i data-feather="menu"></i>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-gradient text-white py-20">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-10 md:mb-0" data-aos="fade-right">
                    <h1 class="text-4xl md:text-5xl font-bold mb-6">Master the Future of Technology</h1>
                    <p class="text-xl mb-8">Join our cutting-edge courses in AI, Quantum Computing, Blockchain and more. Learn from industry experts and build your future.</p>
                    <div class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                        <a href="#" class="px-6 py-3 bg-white text-purple-600 rounded-md font-medium hover:bg-gray-100 transition text-center">Explore Courses</a>
                        <a href="#" class="px-6 py-3 border border-white text-white rounded-md font-medium hover:bg-white hover:text-purple-600 transition text-center">Watch Demo</a>
                    </div>
                </div>
                <div class="md:w-1/2" data-aos="fade-left">
                    <img src="https://tinyurl.com/2s2tcztj" alt="Technology Learning" class="rounded-lg shadow-xl">
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="bg-gray-50 py-16">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                <div class="p-6" data-aos="fade-up">
                    <div class="text-4xl font-bold text-purple-600 mb-2">10,000+</div>
                    <div class="text-gray-600">Students Enrolled</div>
                </div>
                <div class="p-6" data-aos="fade-up" data-aos-delay="100">
                    <div class="text-4xl font-bold text-purple-600 mb-2">50+</div>
                    <div class="text-gray-600">Expert Instructors</div>
                </div>
                <div class="p-6" data-aos="fade-up" data-aos-delay="200">
                    <div class="text-4xl font-bold text-purple-600 mb-2">100+</div>
                    <div class="text-gray-600">Courses Available</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Courses Section -->
    <section class="py-16">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12" data-aos="fade-up">
                <h2 class="text-3xl font-bold text-gray-800 mb-4">Popular Courses</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Choose from our most sought-after courses designed by industry leaders</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Course 1 -->
                <div class="course-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300" data-aos="fade-up">
                    <img src="https://tinyurl.com/3zf8fcc9" alt="AI Course" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <span class="text-sm text-purple-600 font-medium">Doglapan Classes</span>
                            <span class="text-sm text-gray-500">4.9 <i class="fas fa-star text-yellow-400"></i></span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Learning from scretch</h3>
                        <p class="text-gray-600 mb-4">Master the fundamentals of doglapan in society.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-gray-700 font-medium">₹12,999</span>
                            <a href="#" class="text-purple-600 hover:text-purple-700 font-medium">Enroll Now</a>
                        </div>
                    </div>
                </div>
                
                <!-- Course 2 -->
                <div class="course-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300" data-aos="fade-up" data-aos-delay="100">
                    <img src="https://tinyurl.com/5292kr6d" alt="Quantum Course" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <span class="text-sm text-purple-600 font-medium">BE$%EP Classes</span>
                            <span class="text-sm text-gray-500">4.8 <i class="fas fa-star text-yellow-400"></i></span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-2">The Expression</h3>
                        <p class="text-gray-600 mb-4">Learn handle the situation.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-gray-700 font-medium">₹15,999</span>
                            <a href="#" class="text-purple-600 hover:text-purple-700 font-medium">Enroll Now</a>
                        </div>
                    </div>
                </div>
                
                <!-- Course 3 -->
                <div class="course-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300" data-aos="fade-up" data-aos-delay="200">
                    <img src="https://tinyurl.com/4tzr3h8y" alt="Blockchain Course" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-2">
                            <span class="text-sm text-purple-600 font-medium">Testing</span>
                            <span class="text-sm text-gray-500">4.7 <i class="fas fa-star text-yellow-400"></i></span>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Kadak Maal </h3>
                        <p class="text-gray-600 mb-4">Find the better kadak maal</p>
                        <div class="flex justify-between items-center">
                            <span class="text-gray-700 font-medium">₹11,999</span>
                            <a href="#" class="text-purple-600 hover:text-purple-700 font-medium">Enroll Now</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="text-center mt-12" data-aos="fade-up">
                <a href="#" class="px-6 py-3 bg-purple-600 text-white rounded-md font-medium hover:bg-purple-700 transition">View All Courses</a>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="bg-gray-50 py-16">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12" data-aos="fade-up">
                <h2 class="text-3xl font-bold text-gray-800 mb-4">Why Choose Quantum Academy?</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">We provide the best learning experience for future technologies</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white p-8 rounded-lg shadow-sm" data-aos="fade-up">
                    <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="award" class="text-purple-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Industry Experts</h3>
                    <p class="text-gray-600">Learn from professionals working at top tech companies like Google, IBM, and Microsoft.</p>
                </div>
                <div class="bg-white p-8 rounded-lg shadow-sm" data-aos="fade-up" data-aos-delay="100">
                    <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="code" class="text-purple-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Hands-on Projects</h3>
                    <p class="text-gray-600">Gain practical experience by working on real-world projects and case studies.</p>
                </div>
                <div class="bg-white p-8 rounded-lg shadow-sm" data-aos="fade-up" data-aos-delay="200">
                    <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center mb-4">
                        <i data-feather="briefcase" class="text-purple-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">Career Support</h3>
                    <p class="text-gray-600">Get career guidance, resume reviews, and interview preparation from our experts.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-16">
        <div class="container mx-auto px-6">
            <div class="text-center mb-12" data-aos="fade-up">
                <h2 class="text-3xl font-bold text-gray-800 mb-4">What Our Students Say</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Hear from our successful alumni who transformed their careers</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="bg-white p-8 rounded-lg shadow-sm" data-aos="fade-right">
                    <div class="flex items-center mb-4">
                        <img src="http://static.photos/people/200x200/1" alt="Student" class="w-12 h-12 rounded-full object-cover">
                        <div class="ml-4">
                            <h4 class="font-bold text-gray-800">Rahul Sharma</h4>
                            <p class="text-gray-600 text-sm">AI Engineer at Google</p>
                        </div>
                    </div>
                    <p class="text-gray-700">"The AI course at Quantum Academy gave me the skills and confidence to land my dream job at Google. The hands-on projects were incredibly valuable."</p>
                    <div class="flex mt-4">
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                    </div>
                </div>
                <div class="bg-white p-8 rounded-lg shadow-sm" data-aos="fade-left">
                    <div class="flex items-center mb-4">
                        <img src="http://static.photos/people/200x200/2" alt="Student" class="w-12 h-12 rounded-full object-cover">
                        <div class="ml-4">
                            <h4 class="font-bold text-gray-800">Priya Patel</h4>
                            <p class="text-gray-600 text-sm">Blockchain Developer</p>
                        </div>
                    </div>
                    <p class="text-gray-700">"I transitioned from web development to blockchain after taking the course. The instructors were knowledgeable and supportive throughout my journey."</p>
                    <div class="flex mt-4">
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                        <i class="fas fa-star text-yellow-400"></i>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="hero-gradient text-white py-16">
        <div class="container mx-auto px-6 text-center">
            <h2 class="text-3xl md:text-4xl font-bold mb-6" data-aos="fade-up">Ready to Transform Your Career?</h2>
            <p class="text-xl mb-8 max-w-2xl mx-auto" data-aos="fade-up" data-aos-delay="100">Join thousands of students who have accelerated their careers with Quantum Academy</p>
            <div data-aos="fade-up" data-aos-delay="200">
                <a href="#" class="px-8 py-3 bg-white text-purple-600 rounded-md font-medium hover:bg-gray-100 transition inline-block">Get Started Now</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center mb-4">
                        <div class="w-10 h-10 rounded-full bg-purple-600 flex items-center justify-center text-white font-bold">Q</div>
                        <span class="ml-2 text-xl font-bold">Quantum Academy</span>
                    </div>
                    <p class="text-gray-400">Empowering the next generation of technology leaders through cutting-edge education.</p>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4">Courses</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Artificial Intelligence</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Quantum Computing</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Blockchain</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Data Science</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4">Company</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white transition">About Us</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Careers</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Blog</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white transition">Contact</a></li>
                    </ul>
                </div>
                <div>
                    <h3 class="text-lg font-bold mb-4">Connect</h3>
                    <div class="flex space-x-4 mb-4">
                        <a href="#" class="text-gray-400 hover:text-white transition"><i data-feather="facebook"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i data-feather="twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i data-feather="linkedin"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i data-feather="instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i data-feather="youtube"></i></a>
                    </div>
                    <p class="text-gray-400">Email: info@quantumacademy.in</p>
                    <p class="text-gray-400">Phone: +91 9876543210</p>
                </div>
            </div>
            <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
                <p>© 2023 Quantum Academy. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        AOS.init({
            duration: 800,
            easing: 'ease-in-out',
            once: true
        });
        feather.replace();
    </script>
</body>
</html># comedy-classes-
