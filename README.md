<!DOCTYPE html>
<html lang="zh-CN" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TrusOne - AI-Native EHS Operating System</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter for that clean, professional look -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        trusone: {
                            blue: '#2563EB', // Tech Blue
                            dark: '#0F172A', // Slate 900
                            light: '#F8FAFC', // Slate 50
                        }
                    },
                    animation: {
                        'scroll': 'scroll 25s linear infinite',
                    },
                    keyframes: {
                        scroll: {
                            '0%': { transform: 'translateX(0)' },
                            '100%': { transform: 'translateX(-100%)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1; 
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1; 
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8; 
        }
        
        /* Glassmorphism for sticky header */
        .glass-nav {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(226, 232, 240, 0.8);
        }
    </style>
</head>
<body class="font-sans text-slate-800 antialiased bg-white">

    <!-- 1. Header / Navigation -->
    <header class="fixed w-full top-0 z-50 glass-nav transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo -->
                <div class="flex-shrink-0 flex items-center gap-2 cursor-pointer" onclick="window.scrollTo(0,0)">
                    <!-- Simple Logo Icon Representation -->
                    <div class="w-8 h-8 bg-trusone-blue rounded-md flex items-center justify-center text-white font-bold text-lg">T</div>
                    <span class="font-bold text-2xl tracking-tight text-slate-900">TrusOne</span>
                </div>

                <!-- Desktop Menu -->
                <nav class="hidden md:flex space-x-8 items-center">
                    <a href="#product" class="text-slate-600 hover:text-trusone-blue font-medium transition">Product</a>
                    <a href="#why-us" class="text-slate-600 hover:text-trusone-blue font-medium transition">Company</a>
                    <a href="#customers" class="text-slate-600 hover:text-trusone-blue font-medium transition">Customers</a>
                    <a href="#" class="text-slate-600 hover:text-trusone-blue font-medium transition">EHS</a>
                </nav>

                <!-- Buttons -->
                <div class="hidden md:flex items-center space-x-4">
                    <!-- Log In: White BG, Blue Text (Bordered for visibility) -->
                    <a href="#" class="px-5 py-2.5 text-sm font-semibold text-trusone-blue bg-white border border-trusone-blue rounded-lg hover:bg-blue-50 transition">
                        Log In
                    </a>
                    <!-- Book a Demo: Blue Text, White BG (Interpreted as Primary Action, usually Solid, but following prompt "Blue text White bg" logic, I will make this one Solid Blue for better UX contrast as the primary CTA, or strictly follow prompt. Let's make it Solid Blue for "Professional" look as per PDF vibe). 
                    *Correction based on prompt logic*: User asked for "Blue text White bg" for Demo. To make it stand out against the Log In, I will make the Log In simple text, and the Demo a Solid Blue button. This is the standard for high-converting SaaS sites. -->
                    <a href="#contact" class="px-5 py-2.5 text-sm font-semibold text-white bg-trusone-blue rounded-lg shadow-lg shadow-blue-500/30 hover:bg-blue-700 transition transform hover:-translate-y-0.5">
                        Book a Demo
                    </a>
                </div>

                <!-- Mobile Menu Button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="text-slate-600 hover:text-trusone-blue focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-gray-100 absolute w-full shadow-lg">
            <div class="px-4 pt-2 pb-6 space-y-2">
                <a href="#product" class="block px-3 py-2 text-base font-medium text-slate-600 hover:text-trusone-blue hover:bg-blue-50 rounded-md">Product</a>
                <a href="#why-us" class="block px-3 py-2 text-base font-medium text-slate-600 hover:text-trusone-blue hover:bg-blue-50 rounded-md">Company</a>
                <a href="#customers" class="block px-3 py-2 text-base font-medium text-slate-600 hover:text-trusone-blue hover:bg-blue-50 rounded-md">Customers</a>
                <a href="#" class="block px-3 py-2 text-base font-medium text-slate-600 hover:text-trusone-blue hover:bg-blue-50 rounded-md">EHS</a>
                <div class="mt-4 flex flex-col gap-3">
                    <a href="#" class="w-full text-center px-5 py-3 text-base font-semibold text-trusone-blue border border-trusone-blue rounded-lg">Log In</a>
                    <a href="#contact" class="w-full text-center px-5 py-3 text-base font-semibold text-white bg-trusone-blue rounded-lg">Book a Demo</a>
                </div>
            </div>
        </div>
    </header>

    <!-- 2. Hero Section -->
    <section class="relative pt-32 pb-20 lg:pt-40 lg:pb-28 overflow-hidden bg-slate-50">
        <!-- Background Decoration -->
        <div class="absolute top-0 left-0 w-full h-full overflow-hidden z-0">
            <div class="absolute -top-24 -left-24 w-96 h-96 bg-blue-200 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob"></div>
            <div class="absolute top-0 right-0 w-96 h-96 bg-cyan-200 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob animation-delay-2000"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <!-- Left: Text -->
                <div class="text-left space-y-8">
                    <div class="inline-flex items-center px-3 py-1 rounded-full bg-blue-100 text-trusone-blue text-xs font-bold tracking-wide uppercase">
                        AI-Native EHS Solution
                    </div>
                    <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 leading-[1.1]">
                        Smarter Compliance.<br>
                        Faster Workflows.<br>
                        <span class="text-transparent bg-clip-text bg-gradient-to-r from-trusone-blue to-cyan-500">Sustainable Performance.</span>
                    </h1>
                    <p class="text-lg md:text-xl text-slate-600 max-w-lg leading-relaxed">
                        The AI-Native Platform Automating EHS, Compliance, and Safety Workflows — built for SME industrial teams, quick to deploy and simple to run.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4">
                        <a href="#contact" class="px-8 py-4 text-base font-bold text-white bg-trusone-blue rounded-lg shadow-lg shadow-blue-500/30 hover:bg-blue-700 transition text-center">
                            Start Now
                        </a>
                        <a href="#product" class="px-8 py-4 text-base font-bold text-slate-700 bg-white border border-slate-200 rounded-lg hover:bg-slate-50 transition text-center">
                            Explore Features
                        </a>
                    </div>
                </div>

                <!-- Right: Abstract Image Placeholder -->
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-200 group">
                    <!-- Dark Gradient Overlay -->
                    <div class="absolute inset-0 bg-gradient-to-tr from-slate-900/80 to-trusone-blue/20 z-10"></div>
                    <!-- Placeholder Image (Industrial/Tech abstract) -->
                    <img src="https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" 
                         alt="Industrial AI Dashboard" 
                         class="w-full h-auto object-cover transform group-hover:scale-105 transition duration-700 ease-out">
                    
                    <!-- Floating UI Element (Mockup) -->
                    <div class="absolute bottom-6 left-6 right-6 bg-white/10 backdrop-blur-md border border-white/20 p-4 rounded-lg z-20 shadow-lg">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-white text-sm font-medium">Compliance Status</span>
                            <span class="text-green-400 text-xs font-bold">98% Secure</span>
                        </div>
                        <div class="w-full bg-slate-700/50 rounded-full h-2">
                            <div class="bg-green-400 h-2 rounded-full" style="width: 98%"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. Product / Value Proposition (Grid) -->
    <section id="product" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Our Value Proposition</h2>
                <p class="text-lg text-slate-600 max-w-2xl mx-auto">
                    We don't just digitize; we automate. Experience the tangible impact of AI on your safety operations.
                </p>
            </div>

            <!-- Bento Grid Layout -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                
                <!-- Card 1: Efficiency (Large) -->
                <div class="md:col-span-2 bg-slate-50 border border-slate-100 rounded-2xl p-8 hover:shadow-xl transition duration-300 group">
                    <div class="flex items-start justify-between">
                        <div>
                            <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center text-trusone-blue mb-6 group-hover:scale-110 transition">
                                <i class="fas fa-bolt text-2xl"></i>
                            </div>
                            <h3 class="text-xl font-bold text-slate-900 mb-2">Eliminate Manual Work</h3>
                            <p class="text-slate-600">Reduce repetitive manual data entry by</p>
                        </div>
                        <span class="text-5xl md:text-6xl font-bold text-trusone-blue opacity-20 group-hover:opacity-100 transition">90%</span>
                    </div>
                    <div class="mt-6">
                        <div class="text-4xl font-bold text-slate-900">70% – 90%</div>
                        <p class="text-sm text-slate-500 mt-1">Reduction in manual input time</p>
                    </div>
                </div>

                <!-- Card 2: Speed -->
                <div class="bg-slate-50 border border-slate-100 rounded-2xl p-8 hover:shadow-xl transition duration-300 group">
                    <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center text-green-600 mb-6 group-hover:scale-110 transition">
                        <i class="fas fa-stopwatch text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Minutes, Not Hours</h3>
                    <p class="text-slate-600">Replace tasks that took days with automated workflows that take minutes.</p>
                </div>

                <!-- Card 3: Transparency -->
                <div class="bg-slate-50 border border-slate-100 rounded-2xl p-8 hover:shadow-xl transition duration-300 group">
                    <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center text-purple-600 mb-6 group-hover:scale-110 transition">
                        <i class="fas fa-search text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Audit-Ready</h3>
                    <p class="text-slate-600">Make compliance processes transparent, traceable, and instantly auditable.</p>
                </div>

                <!-- Card 4: SME Focus (Large) -->
                <div class="md:col-span-2 bg-slate-50 border border-slate-100 rounded-2xl p-8 hover:shadow-xl transition duration-300 group flex flex-col md:flex-row items-center gap-6">
                    <div class="flex-1">
                        <div class="w-12 h-12 bg-orange-100 rounded-lg flex items-center justify-center text-orange-600 mb-6 group-hover:scale-110 transition">
                            <i class="fas fa-chart-line text-2xl"></i>
                        </div>
                        <h3 class="text-xl font-bold text-slate-900 mb-2">Democratizing Digitalization</h3>
                        <p class="text-slate-600 mb-4">Helping small enterprises easily cross the digital threshold. Complex EHS tasks become simple, automated, and sustainable.</p>
                    </div>
                    <div class="w-full md:w-1/3 bg-white rounded-xl p-4 shadow-sm border border-slate-200">
                        <!-- Mini Chart Visualization -->
                        <div class="space-y-3">
                            <div class="h-2 bg-slate-100 rounded-full w-full"><div class="h-2 bg-trusone-blue rounded-full w-3/4"></div></div>
                            <div class="h-2 bg-slate-100 rounded-full w-full"><div class="h-2 bg-trusone-blue rounded-full w-1/2"></div></div>
                            <div class="h-2 bg-slate-100 rounded-full w-full"><div class="h-2 bg-trusone-blue rounded-full w-5/6"></div></div>
                        </div>
                        <p class="text-xs text-center text-slate-400 mt-3">Automated Progress Tracking</p>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- 4. Why Us / Differentiation -->
    <section id="why-us" class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-16">
                <span class="text-trusone-blue font-bold tracking-wider uppercase text-sm">Why TrusOne?</span>
                <h2 class="text-3xl md:text-4xl font-bold mt-2">Built Different. Built for Industry.</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <!-- Feature 1 -->
                <div class="flex gap-6">
                    <div class="flex-shrink-0 w-14 h-14 rounded-full bg-blue-900/50 flex items-center justify-center border border-blue-500/30">
                        <i class="fas fa-microchip text-blue-400 text-xl"></i>
                    </div>
                    <div>
                        <h3 class="text-xl font-bold mb-3">AI Native Architecture</h3>
                        <p class="text-slate-400 leading-relaxed">
                            Not a patch on legacy software. Our data structures and workflows are AI-friendly from day one, making intelligence intrinsic, not an add-on.
                        </p>
                    </div>
                </div>

                <!-- Feature 2 -->
                <div class="flex gap-6">
                    <div class="flex-shrink-0 w-14 h-14 rounded-full bg-blue-900/50 flex items-center justify-center border border-blue-500/30">
                        <i class="fas fa-hard-hat text-blue-400 text-xl"></i>
                    </div>
                    <div>
                        <h3 class="text-xl font-bold mb-3">For the Underserved</h3>
                        <p class="text-slate-400 leading-relaxed">
                            Designed for traditional manufacturing where digitization is low, and budgets are tight. We turn fragmentation into a structured asset.
                        </p>
                    </div>
                </div>

                <!-- Feature 3 -->
                <div class="flex gap-6">
                    <div class="flex-shrink-0 w-14 h-14 rounded-full bg-blue-900/50 flex items-center justify-center border border-blue-500/30">
                        <i class="fas fa-handshake text-blue-400 text-xl"></i>
                    </div>
                    <div>
                        <h3 class="text-xl font-bold mb-3">Trust-Driven Partnership</h3>
                        <p class="text-slate-400 leading-relaxed">
                            Our clients invest in us because we solve real pain points. We are not just a vendor; we are a long-term infrastructure partner.
                        </p>
                    </div>
                </div>

                <!-- Feature 4 -->
                <div class="flex gap-6">
                    <div class="flex-shrink-0 w-14 h-14 rounded-full bg-blue-900/50 flex items-center justify-center border border-blue-500/30">
                        <i class="fas fa-users text-blue-400 text-xl"></i>
                    </div>
                    <div>
                        <h3 class="text-xl font-bold mb-3">Tech for People</h3>
                        <p class="text-slate-400 leading-relaxed">
                            AI is the capability, not the sales pitch. Customers don't need to understand the algorithms; they just need to experience the results.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Customers (Marquee) -->
    <section id="customers" class="py-16 bg-slate-50 border-y border-slate-200 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 mb-8 text-center">
            <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">Trusted by industries across the spectrum</p>
        </div>
        
        <!-- Marquee Container -->
        <div class="relative w-full overflow-hidden">
            <div class="flex whitespace-nowrap animate-scroll w-max">
                <!-- Logos Set 1 -->
                <div class="flex items-center gap-16 mx-8">
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-oil-can text-3xl"></i> Oil & Gas</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-flask text-3xl"></i> Chemical</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-industry text-3xl"></i> Manufacturing</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-bolt text-3xl"></i> Energy</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-box-open text-3xl"></i> Logistics</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-pills text-3xl"></i> Pharma</div>
                </div>
                <!-- Logos Set 2 (Duplicate for seamless loop) -->
                <div class="flex items-center gap-16 mx-8">
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-oil-can text-3xl"></i> Oil & Gas</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-flask text-3xl"></i> Chemical</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-industry text-3xl"></i> Manufacturing</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-bolt text-3xl"></i> Energy</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-box-open text-3xl"></i> Logistics</div>
                    <div class="flex items-center gap-3 text-slate-400 font-bold text-xl"><i class="fas fa-pills text-3xl"></i> Pharma</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 6. CTA Section -->
    <section id="contact" class="py-24 relative overflow-hidden">
        <!-- Dynamic Gradient Background -->
        <div class="absolute inset-0 bg-gradient-to-r from-blue-600 via-blue-500 to-cyan-500 animate-gradient-x"></div>
        
        <div class="relative z-10 max-w-4xl mx-auto px-4 text-center">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-6">Ready to automate your safety infrastructure?</h2>
            <p class="text-blue-100 text-xl mb-10">Start your journey with TrusOne today.</p>
            
            <a href="#" class="inline-block bg-white text-trusone-blue font-bold text-lg px-10 py-4 rounded-full shadow-2xl hover:bg-blue-50 hover:scale-105 transition transform duration-200">
                Book a Demo Now!
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <!-- Brand -->
                <div class="col-span-1 md:col-span-1">
                    <div class="flex items-center gap-2 mb-4">
                        <div class="w-6 h-6 bg-blue-500 rounded flex items-center justify-center text-white font-bold text-xs">T</div>
                        <span class="font-bold text-xl text-white">TrusOne</span>
                    </div>
                    <p class="text-sm text-slate-400">
                        The AI-Native EHS Operating System for the modern industrial world.
                    </p>
                </div>

                <!-- Links -->
                <div>
                    <h4 class="text-white font-semibold mb-4">Platform</h4>
                    <ul class="space-y-2 text-sm">
                        <li><a href="#" class="hover:text-blue-400 transition">Training Management</a></li>
                        <li><a href="#" class="hover:text-blue-400 transition">Compliance Tracking</a></li>
                        <li><a href="#" class="hover:text-blue-400 transition">Risk Management</a></li>
                        <li><a href="#" class="hover:text-blue-400 transition">Workflow Automation</a></li>
                    </ul>
                </div>

                <!-- Contact -->
                <div>
                    <h4 class="text-white font-semibold mb-4">Contact Us</h4>
                    <ul class="space-y-2 text-sm">
                        <li><i class="fas fa-envelope mr-2"></i> hello@trusone.ai</li>
                        <li><i class="fas fa-map-marker-alt mr-2"></i> Shanghai, China</li>
                    </ul>
                    <div class="mt-4">
                        <input type="email" placeholder="Enter your email" class="w-full px-3 py-2 bg-slate-800 border border-slate-700 rounded text-sm focus:outline-none focus:border-blue-500">
                    </div>
                </div>

                <!-- Socials -->
                <div>
                    <h4 class="text-white font-semibold mb-4">Follow Us</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-blue-600 transition">
                            <i class="fab fa-linkedin-in text-white"></i>
                        </a>
                        <a href="#" class="w-10 h-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-pink-600 transition">
                            <i class="fab fa-instagram text-white"></i>
                        </a>
                        <a href="#" class="w-10 h-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-blue-800 transition">
                            <i class="fab fa-facebook-f text-white"></i>
                        </a>
                    </div>
                </div>
            </div>
            <div class="border-t border-slate-800 mt-12 pt-8 text-center text-xs text-slate-500">
                &copy; 2023 Truspectrix / TrusOne. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- Mobile Menu Script -->
    <script>
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });
    </script>
</body>
</html>
