import React from "react";
import { motion } from "framer-motion";
import { CheckCircle, ShieldCheck, Bot, BarChart3, Users, Target, MessageCircle, Mail, MapPin, Facebook, Crown, Globe } from "lucide-react";

// 🔥 UPDATED: Added FREE DOMAIN WEBSITE GUIDE + LAUNCH SECTION

const plans = [
  {
    name: "Starter Plan",
    label: "For Beginners",
    price: "M300",
    period: "/ month",
    items: ["Forex signals basic access", "1–2 signals per day", "Entry, SL & TP included", "Community group access"],
  },
  {
    name: "Pro Plan",
    label: "For Consistent Traders",
    price: "M600",
    period: "/ month",
    items: ["Premium forex signals", "3–5 signals per day", "Market analysis & forecasts", "Weekly trade breakdown", "Priority support"],
  },
  {
    name: "VIP Plan",
    label: "For Serious Traders",
    price: "M1,200",
    period: "/ month",
    items: ["All premium signals", "Advanced market forecasting", "Mentorship & training access", "Risk management guidance", "Private VIP group", "Weekly live sessions"],
    featured: true,
  },
];

export default function ForVixLandingPage() {
  return (
    <div className="min-h-screen bg-black text-white">

      {/* HERO */}
      <section className="px-6 py-20 text-center">
        <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
          <div className="flex justify-center mb-4 text-yellow-400">
            <Crown /> With God We Conquer
          </div>

          <h1 className="text-5xl font-black mb-4">
            Build Your Trading Website <span className="text-yellow-400">FREE</span>
          </h1>

          <p className="text-zinc-400 max-w-xl mx-auto">
            Launch your professional ForVix trading website using a free domain and hosting — no coding required.
          </p>
        </motion.div>
      </section>

      {/* FREE DOMAIN GUIDE */}
      <section className="px-6 py-16 bg-zinc-950">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-black text-center mb-10">🌐 How to Get a Free Website (Step-by-Step)</h2>

          <div className="space-y-6 text-zinc-300">
            <div className="p-6 border border-zinc-800 rounded-2xl">
              <h3 className="font-bold text-yellow-400">1. Use Free Website Platforms</h3>
              <p>Start with platforms like:</p>
              <ul className="mt-2 space-y-1">
                <li>✔ Netlify (Recommended)</li>
                <li>✔ Vercel</li>
                <li>✔ GitHub Pages</li>
              </ul>
            </div>

            <div className="p-6 border border-zinc-800 rounded-2xl">
              <h3 className="font-bold text-yellow-400">2. Get a Free Domain</h3>
              <p>
                Use: <strong>Freenom.com</strong> to get domains like:
              </p>
              <ul className="mt-2 space-y-1">
                <li>✔ forvix.ml</li>
                <li>✔ forvix.cf</li>
                <li>✔ forvix.ga</li>
              </ul>
            </div>

            <div className="p-6 border border-zinc-800 rounded-2xl">
              <h3 className="font-bold text-yellow-400">3. Upload Your Website</h3>
              <p>
                Upload this landing page to Netlify or Vercel and connect your free domain.
              </p>
            </div>

            <div className="p-6 border border-zinc-800 rounded-2xl">
              <h3 className="font-bold text-yellow-400">4. Connect Domain</h3>
              <p>
                Link your domain to your site using DNS settings (I can guide you step-by-step).
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* CTA */}
      <section className="px-6 py-20 text-center">
        <h2 className="text-4xl font-black mb-4">🚀 Ready to Launch?</h2>
        <p className="text-zinc-400 mb-6">I can help you publish your website LIVE for FREE.</p>

        <div className="flex flex-col md:flex-row gap-4 justify-center">
          <a href="https://wa.me/26659331153" className="bg-green-500 text-black px-6 py-4 rounded-xl font-bold flex items-center gap-2 justify-center">
            <MessageCircle /> WhatsApp Me
          </a>

          <a href="mailto:forvix8@gmail.com" className="border border-yellow-400 text-yellow-400 px-6 py-4 rounded-xl font-bold flex items-center gap-2 justify-center">
            <Mail /> Email Me
          </a>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="text-center text-zinc-500 py-6 border-t border-zinc-900">
        <p>ForVix Trading © All Rights Reserved</p>
      </footer>

    </div>
  );
}
