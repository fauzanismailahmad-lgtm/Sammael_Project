# Sammael_Project
All Project What You Want
"use client"
import { useState } from 'react'

export default function Portfolio() {
  const [formData, setFormData] = useState({name:'', email:'', message:''})
  
  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900/20 to-slate-900 text-white">
      {/* Hero */}
      <section className="min-h-screen flex items-center justify-center px-4 pt-16">
        <div className="text-center max-w-4xl mx-auto">
          <h1 className="text-6xl md:text-7xl font-black bg-gradient-to-r from-white via-purple-400 to-pink-400 bg-clip-text text-transparent mb-6 animate-pulse">
            Sammael
          </h1>
          <p className="text-2xl md:text-3xl font-light mb-8 opacity-90">
            Fullstack Developer
          </p>
          <div className="flex gap-4 justify-center flex-wrap">
            <a href="#projects" className="px-8 py-4 bg-white/10 backdrop-blur-xl border border-white/20 rounded-2xl hover:bg-white/20 transition-all duration-300 font-medium">
              See My Work
            </a>
            <a href="#contact" className="px-8 py-4 border border-white/20 rounded-2xl hover:bg-white/10 transition-all duration-300 font-medium">
              Get In Touch
            </a>
          </div>
        </div>
      </section>

      {/* Projects */}
      <section id="projects" className="py-32 px-4 max-w-7xl mx-auto">
        <h2 className="text-5xl font-black text-center mb-24 bg-gradient-to-r from-white to-purple-300 bg-clip-text text-transparent">
          Projects
        </h2>
        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          {[
            {title:"E-commerce Platform", tech:["Next.js","Tailwind","Stripe"], img:"https://images.unsplash.com/photo-1460925895917-afdab827c52f"},
            {title:"Task Management App", tech:["React","Node.js","MongoDB"], img:"https://images.unsplash.com/photo-1559757148-5c350d0d3c56"},
            {title:"AI Chatbot Dashboard", tech:["Python","FastAPI","Vercel"], img:"https://images.unsplash.com/photo-1687360442953-2a30f1c47b92"}
          ].map((project, i) => (
            <div key={i} className="group bg-white/5 backdrop-blur-xl rounded-3xl p-8 border border-white/10 hover:border-white/20 hover:bg-white/10 transition-all duration-500 hover:-translate-y-2">
              <img src={project.img} alt={project.title} className="w-full h-48 object-cover rounded-2xl mb-6 group-hover:scale-105 transition-transform duration-500" />
              <h3 className="text-2xl font-bold mb-4">{project.title}</h3>
              <div className="flex flex-wrap gap-2 mb-6">
                {project.tech.map(t => (
                  <span key={t} className="px-3 py-1 bg-purple-500/20 backdrop-blur-sm rounded-full text-sm font-medium border border-purple-500/30">
                    {t}
                  </span>
                ))}
              </div>
            </div>
          ))}
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-32 px-4 max-w-2xl mx-auto">
        <h2 className="text-5xl font-black text-center mb-16 bg-gradient-to-r from-white to-purple-300 bg-clip-text text-transparent">
          Let's Work Together
        </h2>
        <form className="space-y-6 bg-white/5 backdrop-blur-xl rounded-3xl p-12 border border-white/10">
          <input type="text" placeholder="Your Name" className="w-full p-5 bg-white/5 border border-white/20 rounded-2xl text-white placeholder-white/60 focus:outline-none focus:border-purple-400 transition-all" />
          <input type="email" placeholder="your@email.com" className="w-full p-5 bg-white/5 border border-white/20 rounded-2xl text-white placeholder-white/60 focus:outline-none focus:border-purple-400 transition-all" />
          <textarea placeholder="Tell me about your project..." rows={5} className="w-full p-5 bg-white/5 border border-white/20 rounded-2xl text-white placeholder-white/60 focus:outline-none focus:border-purple-400 transition-all resize-none"></textarea>
          <button type="submit" className="w-full p-5 bg-gradient-to-r from-purple-600 to-pink-600 rounded-2xl font-bold text-lg hover:from-purple-700 hover:to-pink-700 transition-all duration-300 shadow-2xl hover:shadow-purple-500/25">
            Send Message →
          </button>
        </form>
      </section>
    </div>
  )
}
