# Maria
Osteopath Website
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";
import { Phone, Mail, MapPin } from "lucide-react";
import { useEffect } from "react";

const fadeIn = {
  hidden: { opacity: 0, y: 30 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.6 } },
};

export default function Home() {
  useEffect(() => {
    document.documentElement.style.scrollBehavior = "smooth";
  }, []);

  return (
    <div className="min-h-screen bg-gray-50 text-gray-800 relative">
      {/* Header */}
      <header className="bg-white shadow-md sticky top-0 z-50">
        <div className="max-w-6xl mx-auto flex justify-between items-center p-4">
          <h1 className="text-2xl font-bold text-green-800">MT Biodinamics</h1>
          <nav className="space-x-6 text-lg">
            <a href="#about" className="hover:text-green-600">About</a>
            <a href="#services" className="hover:text-green-600">Services</a>
            <a href="#testimonials" className="hover:text-green-600">Testimonials</a>
            <a href="#contact" className="hover:text-green-600">Contact</a>
            <a href="#booking" className="hover:text-green-600">Booking</a>
          </nav>
        </div>
      </header>

      {/* Hero */}
      <section className="bg-green-50 py-20 text-center">
        <motion.h2
          className="text-4xl font-bold mb-4 text-green-900"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
        >
          Gentle, Holistic Healing Through Osteopathy
        </motion.h2>
        <p className="max-w-2xl mx-auto text-lg text-gray-700 mb-6">
          Helping you restore balance, relieve pain, and improve mobility with personalized osteopathic care.
        </p>
        <a href="#booking">
          <Button size="lg" className="rounded-2xl bg-green-700 hover:bg-green-800">Book an Appointment</Button>
        </a>
      </section>

      {/* About */}
      <motion.section
        id="about"
        className="py-16 max-w-5xl mx-auto px-4"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.3 }}
      >
        <h3 className="text-3xl font-semibold text-green-900 mb-6">About Us</h3>
        <p className="text-lg leading-relaxed text-gray-700">
          At MT Biodinamics, we believe in treating the whole person, not just the symptoms. Our osteopaths use hands-on techniques to support your body’s natural ability to heal, helping with back pain, joint issues, posture, and overall wellness.
        </p>
      </motion.section>

      {/* Services */}
      <motion.section
        id="services"
        className="bg-gray-100 py-16"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.3 }}
      >
        <div className="max-w-6xl mx-auto px-4">
          <h3 className="text-3xl font-semibold text-green-900 mb-10 text-center">Our Services</h3>
          <div className="grid md:grid-cols-3 gap-8">
            {[
              { title: "Back & Neck Pain Relief", desc: "Hands-on treatment to reduce pain, improve posture, and restore mobility." },
              { title: "Sports Injury Recovery", desc: "Tailored care to speed up recovery, reduce inflammation, and prevent re-injury." },
              { title: "Postural Assessments", desc: "Identify imbalances and create a plan to improve alignment and well-being." },
            ].map((service, i) => (
              <Card key={i} className="rounded-2xl shadow-md">
                <CardContent className="p-6">
                  <h4 className="text-xl font-bold mb-2 text-green-800">{service.title}</h4>
                  <p className="text-gray-700">{service.desc}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </motion.section>

      {/* Testimonials */}
      <motion.section
        id="testimonials"
        className="py-16 max-w-6xl mx-auto px-4"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.3 }}
      >
        <h3 className="text-3xl font-semibold text-green-900 mb-10 text-center">What Our Clients Say</h3>
        <div className="grid md:grid-cols-3 gap-8">
          {[
            { name: "Sarah L.", feedback: "I had chronic back pain for years. After just a few sessions, I feel like a new person. Highly recommend!" },
            { name: "James P.", feedback: "Professional, kind, and effective. My sports injury healed faster than I imagined." },
            { name: "Emily R.", feedback: "The holistic approach really worked for me. Not just treatment, but lifestyle advice that made a big difference." },
          ].map((testimonial, i) => (
            <Card key={i} className="rounded-2xl shadow-md bg-white">
              <CardContent className="p-6 text-center">
                <p className="text-gray-700 italic mb-4">“{testimonial.feedback}”</p>
                <h4 className="text-lg font-bold text-green-800">- {testimonial.name}</h4>
              </CardContent>
            </Card>
          ))}
        </div>
      </motion.section>

      {/* Booking */}
      <motion.section
        id="booking"
        className="py-16 max-w-5xl mx-auto px-4"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.3 }}
      >
        <h3 className="text-3xl font-semibold text-green-900 mb-8 text-center">Book an Appointment</h3>
        <p className="text-lg text-gray-700 text-center mb-6">
          Schedule your session easily through our online booking system.
        </p>
        <div className="relative w-full h-[600px] rounded-2xl overflow-hidden shadow-lg border-4 border-green-200">
          <iframe
            src="https://calendly.com/mt-biodinamics/consultation"
            width="100%"
            height="100%"
            frameBorder="0"
            className="rounded-2xl"
            title="Online Booking"
            style={{ backgroundColor: "#f0fff4" }}
          ></iframe>
          <div className="absolute top-0 left-0 w-full h-2 bg-gradient-to-r from-green-400 to-green-600"></div>
        </div>
      </motion.section>

      {/* Contact */}
      <motion.section
        id="contact"
        className="py-16 max-w-6xl mx-auto px-4"
        variants={fadeIn}
        initial="hidden"
        whileInView="visible"
        viewport={{ once: true, amount: 0.3 }}
      >
        <h3 className="text-3xl font-semibold text-green-900 mb-8 text-center">Get in Touch</h3>
        <div className="grid md:grid-cols-2 gap-10">
          <div>
            <p className="text-lg text-gray-700 mb-4">
              We’d love to hear from you. Whether you have questions or want to book an appointment, feel free to reach out.
            </p>
            <ul className="space-y-3 text-gray-700 mb-6">
              <li className="flex items-center gap-2"><Phone className="w-5 h-5 text-green-700" /> (555) 987-6543</li>
              <li className="flex items-center gap-2"><Mail className="w-5 h-5 text-green-700" /> contact@mtbiodinamics.com</li>
              <li className="flex items-center gap-2"><MapPin className="w-5 h-5 text-green-700" /> 456 Health Ave, Wellness City</li>
            </ul>
            <div className="rounded-2xl overflow-hidden shadow-md border border-gray-300 h-64">
              <iframe
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3151.8354345093745!2d144.95373531531668!3d-37.81627997975192!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMzfCsDQ5JzAwLjYiUyAxNDTCsDU3JzE0LjMiRQ!5e0!3m2!1sen!2s!4v1618888888888!5m2!1sen!2s"
                width="100%"
                height="100%"
                style={{ border: 0 }}
                allowFullScreen=""
                loading="lazy"
                title="Clinic Location"
              ></iframe>
            </div>
          </div>
          <form className="space-y-4 bg-white p-6 rounded-2xl shadow-md">
            <input type="text" placeholder="Your Name" className="w-full p-3 border rounded-xl" />
            <input type="email" placeholder="Your Email" className="w-full p-3 border rounded-xl" />
            <textarea placeholder="Your Message" rows="4" className="w-full p-3 border rounded-xl"></textarea>
            <Button className="w-full rounded-2xl bg-green-700 hover:bg-green-800">Send Message</Button>
          </form>
        </div>
      </motion.section>

      {/* Sticky Book Now Button (Mobile) */}
      <div className="fixed bottom-4 right-4 md:hidden z-50">
        <a href="#booking">
          <Button size="lg" className="rounded-full shadow-xl bg-green-700 hover:bg-green-800">
            Book Now
          </Button>
        </a>
      </div>

      {/* Footer */}
      <footer className="bg-green-900 text-white py-6 text-center">
        <p>&copy; {new Date().getFullYear()} MT Biodinamics. All rights reserved.</p>
      </footer>
    </div>
  );
}
