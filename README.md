import * as React from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Monitor, ShoppingBag, Zap, BarChart3, MessageSquare, Video, ArrowRight, Check, CheckCircle2, Menu, X, Globe, Star, Clock } from "lucide-react";
import { cn } from "@/lib/utils";

// --- Types ---

interface Service {
  icon: React.ReactNode;
  title: string;
  description: string;
}
interface Connector {
  icon: React.ReactNode;
  name: string;
  price: string;
  description: string;
  isBundle?: boolean;
}
interface Stat {
  value: string;
  label: string;
  icon: React.ReactNode;
}

// --- Constants ---

const SERVICES: Service[] = [{
  icon: <Monitor className="w-6 h-6 text-blue-500" />,
  title: "Web Design",
  description: "Bespoke digital experiences crafted with precision, focusing on user journey and conversion optimization."
}, {
  icon: <ShoppingBag className="w-6 h-6 text-blue-500" />,
  title: "E-Commerce",
  description: "Scale your retail business with robust platforms that handle high traffic and complex product catalogs."
}, {
  icon: <Zap className="w-6 h-6 text-blue-500" />,
  title: "Custom Integrations",
  description: "Seamlessly connect your CRM, ERP, and marketing tools to automate workflows and save time."
}, {
  icon: <BarChart3 className="w-6 h-6 text-blue-500" />,
  title: "SEO & Analytics",
  description: "Data-driven strategies to improve search rankings and provide actionable insights into user behavior."
}];
const CONNECTORS: Connector[] = [{
  icon: <MessageSquare className="w-6 h-6 text-blue-500" />,
  name: "WhatsApp Connector",
  price: "RM 15/mo",
  description: "Automate customer messages, send order updates, and chat directly from your dashboard."
}, {
  icon: <Video className="w-6 h-6 text-blue-500" />,
  name: "TikTok Connector",
  price: "RM 15/mo",
  description: "Sync your TikTok shop, manage orders, and run ads from one place efficiently."
}];
const STATS: Stat[] = [{
  value: "50+",
  label: "Projects Delivered",
  icon: <Globe className="w-5 h-5 text-blue-500" />
}, {
  value: "98%",
  label: "Client Satisfaction",
  icon: <Star className="w-5 h-5 text-blue-500" />
}, {
  value: "3-Week",
  label: "Average Launch",
  icon: <Clock className="w-5 h-5 text-blue-500" />
}];
const FOOTER_LINKS = [{
  name: "Home",
  href: "#"
}, {
  name: "Services",
  href: "#services"
}, {
  name: "Pricing",
  href: "#pricing"
}, {
  name: "Contact",
  href: "#contact"
}];

// --- Components ---

const Navbar = () => {
  const [isOpen, setIsOpen] = React.useState(false);
  return <nav className="fixed top-0 left-0 right-0 z-50 bg-[#0a0a0a]/80 backdrop-blur-md border-b border-white/5">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-20">
          <div className="flex-shrink-0 flex items-center gap-2">
            <div className="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center">
              <span className="text-white font-black text-xl">S</span>
            </div>
            <span className="text-white font-bold tracking-tighter text-2xl uppercase">Farqin Studio</span>
          </div>
          
          <div className="hidden md:block">
            <div className="ml-10 flex items-baseline space-x-8">
              {FOOTER_LINKS.map(link => <a key={link.name} href={link.href} className="text-gray-300 hover:text-blue-500 px-3 py-2 rounded-md text-sm font-medium transition-colors">
                  {link.name}
                </a>)}
              <button className="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-full text-sm font-semibold transition-all shadow-lg shadow-blue-600/20">
                Start Project
              </button>
            </div>
          </div>

          <div className="md:hidden">
            <button onClick={() => setIsOpen(!isOpen)} className="text-gray-400 hover:text-white p-2">
              {isOpen ? <X /> : <Menu />}
            </button>
          </div>
        </div>
      </div>

      <AnimatePresence>
        {isOpen && <motion.div initial={{
        opacity: 0,
        y: -20
      }} animate={{
        opacity: 1,
        y: 0
      }} exit={{
        opacity: 0,
        y: -20
      }} className="md:hidden bg-[#0a0a0a] border-b border-white/5 px-4 pt-2 pb-6 space-y-2">
            {FOOTER_LINKS.map(link => <a key={link.name} href={link.href} className="block text-gray-300 hover:text-blue-500 px-3 py-2 rounded-md text-base font-medium">
                {link.name}
              </a>)}
            <button className="w-full bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-full text-base font-semibold mt-4">
              Start Project
            </button>
          </motion.div>}
      </AnimatePresence>
    </nav>;
};
const Hero = () => {
  return <section className="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden">
      {/* Background Glows */}
      <div className="absolute top-0 right-0 -mr-20 -mt-20 w-[500px] h-[500px] bg-blue-600/10 blur-[120px] rounded-full" />
      <div className="absolute bottom-0 left-0 -ml-20 -mb-20 w-[400px] h-[400px] bg-blue-900/10 blur-[100px] rounded-full" />

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
        <motion.div initial={{
        opacity: 0,
        y: 20
      }} animate={{
        opacity: 1,
        y: 0
      }} transition={{
        duration: 0.6
      }}>
          <span className="inline-block py-1 px-3 mb-6 rounded-full bg-blue-500/10 border border-blue-500/20 text-blue-500 text-xs font-bold uppercase tracking-widest">
            Next Generation Agency
          </span>
          <h1 className="text-5xl md:text-7xl lg:text-8xl font-black text-white tracking-tighter leading-[0.9] mb-8">
            WE BUILD DIGITAL <br />
            <span className="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-blue-600">
              EXPERIENCES
            </span> <br />
            THAT CONVERT.
          </h1>
          <p className="max-w-2xl mx-auto text-gray-400 text-lg md:text-xl mb-10 leading-relaxed">
            Websites, integrations, and automation for modern businesses. We transform your digital presence into a high-performance growth engine.
          </p>
          <div className="flex flex-col sm:flex-row items-center justify-center gap-4">
            <button className="w-full sm:w-auto bg-blue-600 hover:bg-blue-700 text-white px-10 py-5 rounded-full text-lg font-bold transition-all transform hover:scale-105 flex items-center justify-center gap-2 shadow-2xl shadow-blue-600/30">
              Get Started <ArrowRight className="w-5 h-5" />
            </button>
            <button className="w-full sm:w-auto bg-white/5 hover:bg-white/10 text-white px-10 py-5 rounded-full text-lg font-bold transition-all border border-white/10">
              View Our Work
            </button>
          </div>
        </motion.div>
      </div>
    </section>;
};
const Services = () => {
  return <section id="services" className="py-24 bg-[#0a0a0a]">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="mb-16 text-center">
          <h2 className="text-3xl md:text-5xl font-black text-white mb-4 tracking-tight">Our Services</h2>
          <p className="text-gray-400 max-w-xl mx-auto">Comprehensive digital solutions tailored to elevate your brand's digital presence and operational efficiency.</p>
        </div>
        
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          {SERVICES.map((service, index) => <motion.div key={index} initial={{
          opacity: 0,
          y: 20
        }} whileInView={{
          opacity: 1,
          y: 0
        }} transition={{
          delay: index * 0.1
        }} viewport={{
          once: true
        }} className="p-8 rounded-3xl bg-neutral-900/50 border border-white/5 hover:border-blue-500/30 hover:bg-neutral-900 transition-all group">
              <div className="mb-6 p-3 bg-blue-500/10 rounded-2xl w-fit group-hover:scale-110 transition-transform">
                {service.icon}
              </div>
              <h3 className="text-xl font-bold text-white mb-4">{service.title}</h3>
              <p className="text-gray-400 text-sm leading-relaxed">{service.description}</p>
            </motion.div>)}
        </div>
      </div>
    </section>;
};
const Connectors = () => {
  return <section id="pricing" className="py-24 bg-[#0a0a0a] relative overflow-hidden">
      {/* Decorative lines */}
      <div className="absolute inset-0 opacity-[0.03] pointer-events-none">
        <div className="absolute top-0 left-1/4 w-[1px] h-full bg-white" />
        <div className="absolute top-0 left-2/4 w-[1px] h-full bg-white" />
        <div className="absolute top-0 left-3/4 w-[1px] h-full bg-white" />
      </div>

      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="mb-16 text-center">
          <h2 className="text-3xl md:text-5xl font-black text-white mb-4 tracking-tight uppercase">Supercharge Your Business</h2>
          <p className="text-gray-400 max-w-xl mx-auto">Seamless connectors to integrate your favorite platforms into one powerful unified dashboard.</p>
        </div>

        <div className="flex flex-col lg:flex-row items-stretch justify-center gap-8 mb-12">
          {CONNECTORS.map((connector, index) => <motion.div key={index} initial={{
          opacity: 0,
          x: index === 0 ? -20 : 20
        }} whileInView={{
          opacity: 1,
          x: 0
        }} viewport={{
          once: true
        }} className="flex-1 p-10 rounded-[2.5rem] bg-neutral-900/40 border border-white/5 flex flex-col items-center text-center relative overflow-hidden">
              <div className="mb-8 p-5 bg-white/5 rounded-3xl">
                {connector.icon}
              </div>
              <h3 className="text-2xl font-bold text-white mb-2">{connector.name}</h3>
              <div className="text-4xl font-black text-blue-500 mb-6">{connector.price}</div>
              <p className="text-gray-400 mb-10 leading-relaxed">{connector.description}</p>
              <button className="mt-auto w-full py-4 rounded-2xl bg-white/5 hover:bg-blue-600 text-white font-bold transition-all border border-white/10 hover:border-blue-500">
                Add to Plan
              </button>
            </motion.div>)}
        </div>

        {/* Bundle Card */}
        <motion.div initial={{
        opacity: 0,
        y: 20
      }} whileInView={{
        opacity: 1,
        y: 0
      }} viewport={{
        once: true
      }} className="max-w-4xl mx-auto p-10 rounded-[2.5rem] bg-gradient-to-br from-blue-600 to-blue-800 border border-blue-400/20 relative group shadow-2xl shadow-blue-600/20">
          <div className="absolute top-6 right-8">
            <span className="bg-white/20 backdrop-blur-md text-white text-xs font-black px-4 py-2 rounded-full uppercase tracking-widest border border-white/20">
              Best Value
            </span>
          </div>

          <div className="flex flex-col md:flex-row items-center gap-10">
            <div className="flex-1">
              <h3 className="text-3xl font-black text-white mb-4 uppercase tracking-tight">The Ultimate Bundle</h3>
              <p className="text-blue-100 mb-6 text-lg">Get both WhatsApp and TikTok connectors at a discounted rate. Unified communication and marketing in one suite.</p>
              <ul className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                {["WhatsApp Automation", "TikTok Shop Sync", "Priority Support", "Unified Dashboard"].map(item => <li key={item} className="flex items-center gap-2 text-white/90 font-semibold">
                    <CheckCircle2 className="w-5 h-5 text-blue-300" />
                    <span>{item}</span>
                  </li>)}
              </ul>
            </div>
            <div className="text-center md:text-right flex flex-col items-center md:items-end">
              <div className="text-white/70 line-through text-lg font-bold">RM 30/mo</div>
              <div className="text-5xl font-black text-white mb-6">RM 25/mo</div>
              <button className="bg-white text-blue-700 hover:bg-blue-50 px-10 py-5 rounded-2xl font-black text-lg transition-all shadow-xl shadow-black/20 transform group-hover:scale-105">
                Claim Bundle
              </button>
            </div>
          </div>
        </motion.div>
      </div>
    </section>;
};
const WhyUs = () => {
  return <section className="py-32 bg-neutral-900/30">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-16">
          {STATS.map((stat, index) => <motion.div key={index} initial={{
          opacity: 0,
          scale: 0.9
        }} whileInView={{
          opacity: 1,
          scale: 1
        }} transition={{
          delay: index * 0.1
        }} viewport={{
          once: true
        }} className="flex flex-col items-center text-center">
              <div className="mb-6 p-4 bg-blue-500/10 rounded-full">
                {stat.icon}
              </div>
              <div className="text-5xl font-black text-white mb-2 tracking-tighter">{stat.value}</div>
              <div className="text-gray-400 font-medium uppercase tracking-widest text-sm">{stat.label}</div>
            </motion.div>)}
        </div>
      </div>
    </section>;
};
const CTASection = () => {
  return <section id="contact" className="py-24 bg-[#0a0a0a]">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <motion.div initial={{
        opacity: 0,
        y: 40
      }} whileInView={{
        opacity: 1,
        y: 0
      }} viewport={{
        once: true
      }} className="relative rounded-[3rem] bg-gradient-to-b from-neutral-900 to-[#0a0a0a] p-12 md:p-24 text-center overflow-hidden border border-white/5">
          {/* Abstract elements */}
          <div className="absolute top-0 right-0 w-[400px] h-[400px] bg-blue-600/5 blur-[100px] rounded-full pointer-events-none" />
          
          <h2 className="text-4xl md:text-6xl font-black text-white mb-6 tracking-tight uppercase">Ready to grow online?</h2>
          <p className="text-gray-400 text-xl max-w-2xl mx-auto mb-12">
            Let's talk about your project and see how we can build something exceptional together.
          </p>
          <div className="flex flex-col sm:flex-row items-center justify-center gap-6">
            <button className="w-full sm:w-auto bg-blue-600 hover:bg-blue-700 text-white px-12 py-6 rounded-full text-xl font-bold transition-all shadow-2xl shadow-blue-600/30">
              Book a Free Call
            </button>
            <div className="flex items-center gap-4 text-white font-semibold">
              <div className="flex -space-x-3">
                {[1, 2, 3].map(i => <div key={i} className="w-10 h-10 rounded-full border-2 border-neutral-900 bg-neutral-800 flex items-center justify-center text-[10px] text-gray-500">
                    ID
                  </div>)}
              </div>
              <span>Join 50+ successful brands</span>
            </div>
          </div>
        </motion.div>
      </div>
    </section>;
};
const Footer = () => {
  return <footer className="bg-[#0a0a0a] border-t border-white/5 pt-20 pb-10">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-12 mb-20">
          <div className="flex flex-col gap-4">
            <div className="flex items-center gap-2">
              <div className="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center">
                <span className="text-white font-black text-xl">S</span>
              </div>
              <span className="text-white font-bold tracking-tighter text-2xl uppercase">Farqin Studio</span>
            </div>
            <p className="text-gray-500 max-w-xs text-sm leading-relaxed">
              Crafting premium digital experiences for forward-thinking companies worldwide.
            </p>
          </div>

          <div className="flex flex-wrap gap-8 md:gap-16">
            <div className="flex flex-col gap-6">
              <span className="text-white font-bold uppercase tracking-widest text-xs">Navigation</span>
              {FOOTER_LINKS.map(link => <a key={link.name} href={link.href} className="text-gray-500 hover:text-blue-500 transition-colors text-sm">
                  {link.name}
                </a>)}
            </div>
            <div className="flex flex-col gap-6">
              <span className="text-white font-bold uppercase tracking-widest text-xs">Legal</span>
              <a href="#" className="text-gray-500 hover:text-blue-500 transition-colors text-sm">Privacy Policy</a>
              <a href="#" className="text-gray-500 hover:text-blue-500 transition-colors text-sm">Terms of Service</a>
              <a href="#" className="text-gray-500 hover:text-blue-500 transition-colors text-sm">Cookies</a>
            </div>
            <div className="flex flex-col gap-6">
              <span className="text-white font-bold uppercase tracking-widest text-xs">Contact</span>
              <span className="text-gray-500 text-sm">farqinwebdesigns@gmail.com</span>
              <span className="text-gray-500 text-sm">+60 011 1003 9225</span>
              <a href="https://wa.me/601110039225" target="_blank" rel="noopener noreferrer" className="text-[#25D366] hover:text-[#1ebe5d] transition-colors text-sm font-medium">
                WhatsApp Us
              </a>
            </div>
          </div>
        </div>

        <div className="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p className="text-gray-600 text-sm">
            © {new Date().getFullYear()} FARQIN STUDIO. All rights reserved.
          </p>
          <div className="flex items-center gap-6">
            {/* Social Placeholders */}
            {["Twitter", "LinkedIn", "Instagram", "Dribbble"].map(social => <a key={social} href="#" className="text-gray-600 hover:text-white transition-colors text-xs font-bold uppercase tracking-widest">
                {social}
              </a>)}
          </div>
        </div>
      </div>
    </footer>;
};
const WhatsAppFloat = () => {
  return <a href="https://wa.me/601110039225" target="_blank" rel="noopener noreferrer" className="fixed bottom-6 right-6 z-50 flex items-center gap-2 bg-[#25D366] hover:bg-[#1ebe5d] text-white px-5 py-3 rounded-full shadow-lg shadow-[#25D366]/30 font-semibold text-sm transition-all hover:scale-105" aria-label="Chat with us on WhatsApp">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" className="w-5 h-5 flex-shrink-0" aria-hidden="true">
        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z" />
        <path d="M12 0C5.373 0 0 5.373 0 12c0 2.126.554 4.121 1.523 5.855L.057 23.885a.75.75 0 00.92.92l6.085-1.457A11.945 11.945 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.75a9.714 9.714 0 01-4.92-1.336l-.352-.21-3.624.868.882-3.54-.229-.364A9.712 9.712 0 012.25 12C2.25 6.615 6.615 2.25 12 2.25S21.75 6.615 21.75 12 17.385 21.75 12 21.75z" />
      </svg>
      <span>Chat with us</span>
    </a>;
};
export const StudioLandingPage = () => {
  return <div className="min-h-screen bg-[#0a0a0a] selection:bg-blue-500 selection:text-white font-sans text-white antialiased overflow-x-hidden">
      <Navbar />
      <main>
        <Hero />
        <Services />
        <Connectors />
        <WhyUs />
        <CTASection />
      </main>
      <Footer />
      <WhatsAppFloat />
    </div>;
};
