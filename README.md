export default function ChaiCornorLandingPage() { const menuItems = [ { name: 'Chai + Bun Maska', price: '₹25' }, { name: 'Chai + Pakora', price: '₹20' }, { name: 'Coffee', price: '₹25' }, { name: 'Cold Coffee', price: '₹55' }, { name: 'Oreo Shake', price: '₹64' }, { name: 'Banana Shake', price: '₹40' }, ];

return ( <div className="min-h-screen bg-[#f7f0e8] text-[#2f1b12] font-sans"> {/* Hero Section */} <section className="relative overflow-hidden bg-gradient-to-br from-[#5c3b2e] via-[#8b5a3c] to-[#d6a46b] text-white"> <div className="absolute inset-0 opacity-10 bg-[radial-gradient(circle_at_top_right,_white,_transparent_40%)]"></div>

<div className="relative max-w-7xl mx-auto px-6 py-24 lg:py-32 grid lg:grid-cols-2 gap-14 items-center">
      <div>
        <p className="uppercase tracking-[0.4em] text-sm text-[#ffe7c2] mb-4">
          Taste • Vibes • Memories
        </p>

        <h1 className="text-5xl md:text-7xl font-black leading-tight mb-6">
          chai <span className="text-[#ffd08a]">cornor</span>
        </h1>

        <p className="text-lg md:text-xl text-[#f6e7d7] leading-relaxed max-w-xl mb-8">
          A cozy chai spot where every sip feels warm, every snack feels
          homemade, and every visit becomes a memory.
        </p>

        <div className="flex flex-wrap gap-4">
          <a
            href="#menu"
            className="px-7 py-4 rounded-2xl bg-[#ffd08a] text-[#4b2f22] font-bold shadow-lg hover:scale-105 transition"
          >
            Explore Menu
          </a>

          <a
            href="#contact"
            className="px-7 py-4 rounded-2xl border border-white/40 bg-white/10 backdrop-blur-md font-semibold hover:bg-white/20 transition"
          >
            Contact Us
          </a>
        </div>
      </div>

      <div className="relative flex justify-center">
        <div className="w-full max-w-md rounded-[2rem] bg-white/10 backdrop-blur-xl border border-white/20 p-8 shadow-2xl">
          <div className="bg-[#fff5ea] rounded-[2rem] p-8 text-[#3b2417] shadow-inner">
            <div className="text-7xl mb-4 text-center">☕</div>

            <h2 className="text-3xl font-extrabold text-center mb-4">
              Sip the Vibe
            </h2>

            <p className="text-center leading-relaxed text-[#6b4b3a]">
              Bold chai, creamy coffee, refreshing shakes and crispy snacks
              crafted for every mood.
            </p>

            <div className="mt-8 grid grid-cols-2 gap-4 text-center">
              <div className="bg-[#f2dfca] rounded-2xl p-4">
                <p className="text-2xl font-black">6+</p>
                <p className="text-sm">Popular Items</p>
              </div>

              <div className="bg-[#f2dfca] rounded-2xl p-4">
                <p className="text-2xl font-black">100%</p>
                <p className="text-sm">Fresh Taste</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Brand Philosophy */}
  <section className="max-w-6xl mx-auto px-6 py-20">
    <div className="grid md:grid-cols-3 gap-8">
      <div className="bg-white rounded-3xl p-8 shadow-lg border border-[#ecd9c4]">
        <h3 className="text-2xl font-extrabold mb-4 text-[#5c3b2e]">
          COLOR
        </h3>
        <p className="text-[#5a4639] leading-relaxed">
          Wo rang jo tere brand ki pehchaan ban jaaye. Logo nahi — sirf ek
          sahi color aur log tujhe yaad rakhenge.
        </p>
      </div>

      <div className="bg-white rounded-3xl p-8 shadow-lg border border-[#ecd9c4]">
        <h3 className="text-2xl font-extrabold mb-4 text-[#5c3b2e]">
          TYPOGRAPHY
        </h3>
        <p className="text-[#5a4639] leading-relaxed">
          Font ek feeling hai. Bold = confidence. Thin = elegance. Rounded
          = friendly.
        </p>
      </div>

      <div className="bg-white rounded-3xl p-8 shadow-lg border border-[#ecd9c4]">
        <h3 className="text-2xl font-extrabold mb-4 text-[#5c3b2e]">
          NATURE
        </h3>
        <p className="text-[#5a4639] leading-relaxed">
          Business? Portfolio? Creator? Teeno ka brand alag hota hai — aur
          Chai Cornor apni warmth aur simplicity se yaad rehta hai.
        </p>
      </div>
    </div>
  </section>

  {/* Menu Section */}
  <section id="menu" className="bg-[#fff8f1] py-24 px-6">
    <div className="max-w-6xl mx-auto">
      <div className="text-center mb-16">
        <p className="uppercase tracking-[0.3em] text-[#9b6c4c] text-sm mb-3">
          Freshly Brewed
        </p>
        <h2 className="text-4xl md:text-5xl font-black text-[#4b2f22] mb-4">
          Our Menu
        </h2>
        <p className="text-[#6b4b3a] max-w-2xl mx-auto">
          Every item is made to bring comfort, energy and good vibes.
        </p>
      </div>

      <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        {menuItems.map((item, index) => (
          <div
            key={index}
            className="group bg-white rounded-3xl p-8 shadow-md border border-[#edd7c1] hover:-translate-y-2 hover:shadow-2xl transition duration-300"
          >
            <div className="flex items-center justify-between mb-6">
              <div className="w-14 h-14 rounded-2xl bg-[#f2dfca] flex items-center justify-center text-2xl">
                ☕
              </div>

              <span className="text-2xl font-black text-[#8b5a3c]">
                {item.price}
              </span>
            </div>

            <h3 className="text-2xl font-bold text-[#3b2417] mb-3">
              {item.name}
            </h3>

            <p className="text-[#6b4b3a] leading-relaxed">
              Deliciously prepared with rich flavors and cafe-style comfort.
            </p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Contact Section */}
  <section id="contact" className="py-24 px-6">
    <div className="max-w-6xl mx-auto grid lg:grid-cols-2 gap-14 items-center">
      <div>
        <p className="uppercase tracking-[0.3em] text-[#9b6c4c] text-sm mb-3">
          Get In Touch
        </p>

        <h2 className="text-4xl md:text-5xl font-black text-[#4b2f22] mb-6">
          Contact Us
        </h2>

        <p className="text-[#5a4639] text-lg leading-relaxed mb-8">
          Want to connect, order, or collaborate? Reach out anytime — we’d
          love to hear from you.
        </p>

        <div className="space-y-5">
          <div className="bg-white rounded-2xl p-5 shadow border border-[#ecd9c4]">
            <p className="text-sm uppercase tracking-wider text-[#9b6c4c] mb-1">
              Phone
            </p>
            <p className="text-xl font-bold text-[#3b2417]">
              9473440690
            </p>
          </div>

          <div className="bg-white rounded-2xl p-5 shadow border border-[#ecd9c4]">
            <p className="text-sm uppercase tracking-wider text-[#9b6c4c] mb-1">
              Email
            </p>
            <p className="text-xl font-bold text-[#3b2417] break-all">
              mukundkumarjnvm@gmail.com
            </p>
          </div>
        </div>
      </div>

      <div className="bg-white rounded-[2rem] shadow-2xl border border-[#ecd9c4] p-8">
        <form className="space-y-6">
          <div>
            <label className="block mb-2 font-semibold text-[#4b2f22]">
              Full Name
            </label>
            <input
              type="text"
              placeholder="Enter your name"
              className="w-full rounded-2xl border border-[#d9bfa7] px-5 py-4 outline-none focus:ring-2 focus:ring-[#8b5a3c]"
            />
          </div>

          <div>
            <label className="block mb-2 font-semibold text-[#4b2f22]">
              Email Address
            </label>
            <input
              type="email"
              placeholder="Enter your email"
              className="w-full rounded-2xl border border-[#d9bfa7] px-5 py-4 outline-none focus:ring-2 focus:ring-[#8b5a3c]"
            />
          </div>

          <div>
            <label className="block mb-2 font-semibold text-[#4b2f22]">
              Message
            </label>
            <textarea
              rows="5"
              placeholder="Write your message"
              className="w-full rounded-2xl border border-[#d9bfa7] px-5 py-4 outline-none focus:ring-2 focus:ring-[#8b5a3c]"
            ></textarea>
          </div>

          <button
            type="submit"
            className="w-full bg-[#5c3b2e] hover:bg-[#4a2f24] text-white py-4 rounded-2xl font-bold text-lg transition"
          >
            Send Message
          </button>
        </form>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-[#2f1b12] text-[#f5e7d8] py-10 px-6">
    <div className="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
      <div>
        <h3 className="text-3xl font-black mb-2">chai cornor</h3>
        <p className="text-[#d5c2b0]">
          Serving warmth, taste and comfort in every cup.
        </p>
      </div>

      <div className="text-center md:text-right">
        <p className="font-semibold">9473440690</p>
        <p className="text-[#d5c2b0]">mukundkumarjnvm@gmail.com</p>
      </div>
    </div>
  </footer>
</div>

); }