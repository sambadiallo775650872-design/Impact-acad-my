cat > /mnt/user-data/outputs/impact-academy.jsx << 'ENDOFFILE'
import { useState, useEffect, useRef } from "react";

// ─── INITIAL DATA ───────────────────────────────────────────────────────────
const INITIAL_FORMATIONS = [
  {
    id: 1, category: "Développement Personnel",
    title: "Maîtrisez votre Mindset", price: 97, promo: 197,
    duration: "6 semaines", level: "Débutant", students: 1240,
    image: "https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?w=600&q=80",
    description: "Transformez vos croyances limitantes et développez une mentalité de champion pour atteindre tous vos objectifs.",
    modules: ["Introduction au mindset", "Croyances & identité", "Habitudes de succès", "Gestion des émotions", "Vision & objectifs", "Action massive"]
  },
  {
    id: 2, category: "Commerce & Business",
    title: "Lancer son Business en 30 Jours", price: 197, promo: 397,
    duration: "4 semaines", level: "Intermédiaire", students: 876,
    image: "https://images.unsplash.com/photo-1507679799987-c73779587ccf?w=600&q=80",
    description: "De l'idée à votre premier client : un programme intensif pour lancer une activité rentable rapidement.",
    modules: ["Trouver votre idée", "Valider le marché", "Offre irrésistible", "Acquisition clients", "Vente & closing", "Scaling"]
  },
  {
    id: 3, category: "Développement Personnel",
    title: "Leadership & Influence", price: 147, promo: 297,
    duration: "5 semaines", level: "Avancé", students: 632,
    image: "https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=600&q=80",
    description: "Devenez le leader que les autres suivent naturellement. Maîtrisez l'art de l'influence et de la communication.",
    modules: ["Posture de leader", "Communication puissante", "Gestion d'équipe", "Prise de décision", "Influence éthique", "Vision collective"]
  },
  {
    id: 4, category: "Finance & Investissement",
    title: "Liberté Financière", price: 247, promo: 497,
    duration: "8 semaines", level: "Tous niveaux", students: 1890,
    image: "https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?w=600&q=80",
    description: "Construisez votre indépendance financière grâce à des stratégies concrètes d'épargne, d'investissement et de revenus passifs.",
    modules: ["Psychologie de l'argent", "Budget & épargne", "Bourse & ETF", "Immobilier", "Business passif", "Plan 10 ans"]
  },
  {
    id: 5, category: "Santé & Énergie",
    title: "Énergie Maximale", price: 77, promo: 147,
    duration: "3 semaines", level: "Débutant", students: 2100,
    image: "https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=600&q=80",
    description: "Optimisez votre corps et votre esprit pour performer au plus haut niveau chaque jour. Alimentation, sport, sommeil.",
    modules: ["Nutrition haute performance", "Routine matinale", "Sport & récupération", "Sommeil profond", "Gestion du stress", "Routines durables"]
  },
  {
    id: 6, category: "Commerce & Business",
    title: "Maîtrise des Réseaux Sociaux", price: 127, promo: 247,
    duration: "4 semaines", level: "Débutant", students: 1450,
    image: "https://images.unsplash.com/photo-1611162617474-5b21e879e113?w=600&q=80",
    description: "Créez une présence digitale puissante, construisez votre audience et monétisez vos réseaux sociaux.",
    modules: ["Stratégie de contenu", "Instagram & TikTok", "Personal branding", "Monétisation", "Publicité payante", "Automatisation"]
  }
];

const INITIAL_APPOINTMENTS = [
  { id: 1, name: "Sophie Martin", email: "sophie@email.com", date: "2026-06-10", time: "10:00", type: "Coaching individuel", status: "confirmé" },
  { id: 2, name: "Marc Dupont", email: "marc@email.com", date: "2026-06-11", time: "14:00", type: "Découverte formation", status: "en attente" },
  { id: 3, name: "Léa Bernard", email: "lea@email.com", date: "2026-06-12", time: "11:00", type: "Suivi programme", status: "confirmé" },
];

const INITIAL_ORDERS = [
  { id: "#001", client: "Sophie Martin", formation: "Maîtrisez votre Mindset", amount: 97, date: "2026-05-28", status: "payé" },
  { id: "#002", client: "Thomas Leroy", formation: "Liberté Financière", amount: 247, date: "2026-05-30", status: "payé" },
  { id: "#003", client: "Julie Chen", formation: "Lancer son Business", amount: 197, date: "2026-06-01", status: "payé" },
  { id: "#004", client: "Marc Dupont", formation: "Leadership & Influence", amount: 147, date: "2026-06-01", status: "en attente" },
];

const CATEGORIES = ["Toutes", "Développement Personnel", "Commerce & Business", "Finance & Investissement", "Santé & Énergie"];

// ─── ICONS ──────────────────────────────────────────────────────────────────
const Icon = ({ name, size = 20 }) => {
  const icons = {
    home: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9,22 9,12 15,12 15,22"/></svg>,
    book: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>,
    calendar: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>,
    credit: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><rect x="1" y="4" width="22" height="16" rx="2" ry="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>,
    settings: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>,
    play: <svg width={size} height={size} viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="10"/><polygon points="10,8 16,12 10,16" fill="white"/></svg>,
    star: <svg width={size} height={size} viewBox="0 0 24 24" fill="currentColor"><polygon points="12,2 15.09,8.26 22,9.27 17,14.14 18.18,21.02 12,17.77 5.82,21.02 7,14.14 2,9.27 8.91,8.26"/></svg>,
    users: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>,
    plus: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>,
    check: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5"><polyline points="20,6 9,17 4,12"/></svg>,
    close: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>,
    edit: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>,
    trash: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><polyline points="3,6 5,6 21,6"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></svg>,
    upload: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><polyline points="16,16 12,12 8,16"/><line x1="12" y1="12" x2="12" y2="21"/><path d="M20.39 18.39A5 5 0 0 0 18 9h-1.26A8 8 0 1 0 3 16.3"/></svg>,
    trending: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><polyline points="23,6 13.5,15.5 8.5,10.5 1,18"/><polyline points="17,6 23,6 23,12"/></svg>,
    zap: <svg width={size} height={size} viewBox="0 0 24 24" fill="currentColor"><polygon points="13,2 3,14 12,14 11,22 21,10 12,10"/></svg>,
    arrow: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12,5 19,12 12,19"/></svg>,
    menu: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></svg>,
    lock: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>,
    image: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21,15 16,10 5,21"/></svg>,
    video: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><polygon points="23,7 16,12 23,17"/><rect x="1" y="5" width="15" height="14" rx="2" ry="2"/></svg>,
    dashboard: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>,
  };
  return icons[name] || null;
};

// ─── MAIN APP ───────────────────────────────────────────────────────────────
export default function ImpactAcademy() {
  const [page, setPage] = useState("home");
  const [adminLoggedIn, setAdminLoggedIn] = useState(false);
  const [showAdminLogin, setShowAdminLogin] = useState(false);
  const [formations, setFormations] = useState(INITIAL_FORMATIONS);
  const [appointments, setAppointments] = useState(INITIAL_APPOINTMENTS);
  const [orders, setOrders] = useState(INITIAL_ORDERS);
  const [selectedFormation, setSelectedFormation] = useState(null);
  const [selectedCategory, setSelectedCategory] = useState("Toutes");
  const [cartItem, setCartItem] = useState(null);
  const [showPayment, setShowPayment] = useState(false);
  const [showBooking, setShowBooking] = useState(false);
  const [notification, setNotification] = useState(null);
  const [mobileMenu, setMobileMenu] = useState(false);
  const [adminPw, setAdminPw] = useState("");
  const [adminTab, setAdminTab] = useState("dashboard");

  const notify = (msg, type = "success") => {
    setNotification({ msg, type });
    setTimeout(() => setNotification(null), 3500);
  };

  const filteredFormations = selectedCategory === "Toutes"
    ? formations
    : formations.filter(f => f.category === selectedCategory);

  const totalRevenue = orders.filter(o => o.status === "payé").reduce((s, o) => s + o.amount, 0);

  return (
    <div style={{ fontFamily: "'DM Sans', sans-serif", background: "#0a0a0f", minHeight: "100vh", color: "#fff" }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        ::-webkit-scrollbar { width: 6px; } ::-webkit-scrollbar-track { background: #0a0a0f; } ::-webkit-scrollbar-thumb { background: #ff6b35; border-radius: 3px; }
        h1,h2,h3,h4 { font-family: 'Syne', sans-serif; }
        input,textarea,select { font-family: 'DM Sans', sans-serif; }
        button { cursor: pointer; font-family: 'DM Sans', sans-serif; }
        @keyframes fadeUp { from { opacity:0; transform:translateY(20px); } to { opacity:1; transform:none; } }
        @keyframes slideIn { from { opacity:0; transform:translateX(-20px); } to { opacity:1; transform:none; } }
        @keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:0.6; } }
        @keyframes spin { to { transform: rotate(360deg); } }
        .fade-up { animation: fadeUp 0.5s ease both; }
        .card-hover { transition: transform 0.3s, box-shadow 0.3s; }
        .card-hover:hover { transform: translateY(-6px); box-shadow: 0 20px 60px rgba(255,107,53,0.15); }
      `}</style>

      {/* NOTIFICATION */}
      {notification && (
        <div style={{
          position: "fixed", top: 24, right: 24, zIndex: 9999,
          background: notification.type === "success" ? "#22c55e" : "#ef4444",
          color: "#fff", padding: "14px 22px", borderRadius: 12,
          fontWeight: 500, fontSize: 14, boxShadow: "0 8px 30px rgba(0,0,0,0.3)",
          animation: "slideIn 0.3s ease"
        }}>{notification.msg}</div>
      )}

      {/* NAV */}
      <nav style={{
        position: "fixed", top: 0, left: 0, right: 0, zIndex: 100,
        background: "rgba(10,10,15,0.92)", backdropFilter: "blur(20px)",
        borderBottom: "1px solid rgba(255,107,53,0.15)",
        display: "flex", alignItems: "center", justifyContent: "space-between",
        padding: "0 4vw", height: 70
      }}>
        <div onClick={() => setPage("home")} style={{ cursor: "pointer", display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 36, height: 36, background: "linear-gradient(135deg, #ff6b35, #f7931e)", borderRadius: 10, display: "flex", alignItems: "center", justifyContent: "center" }}>
            <Icon name="zap" size={18} />
          </div>
          <span style={{ fontFamily: "Syne", fontWeight: 800, fontSize: 20, letterSpacing: "-0.02em" }}>
            IMPACT <span style={{ color: "#ff6b35" }}>ACADEMY</span>
          </span>
        </div>
        <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
          {[["home","Accueil"],["formations","Formations"],["booking","Réserver"],["contact","Contact"]].map(([p, label]) => (
            <button key={p} onClick={() => { setPage(p); setMobileMenu(false); }} style={{
              background: page === p ? "rgba(255,107,53,0.15)" : "none",
              color: page === p ? "#ff6b35" : "rgba(255,255,255,0.7)",
              border: page === p ? "1px solid rgba(255,107,53,0.3)" : "1px solid transparent",
              padding: "8px 16px", borderRadius: 8, fontSize: 14, fontWeight: 500, transition: "all 0.2s"
            }}>{label}</button>
          ))}
          <button onClick={() => adminLoggedIn ? setPage("admin") : setShowAdminLogin(true)} style={{
            background: adminLoggedIn ? "rgba(255,107,53,0.2)" : "rgba(255,255,255,0.05)",
            color: adminLoggedIn ? "#ff6b35" : "rgba(255,255,255,0.5)",
            border: "1px solid rgba(255,107,53,0.2)", padding: "8px 14px", borderRadius: 8, fontSize: 13, display: "flex", alignItems: "center", gap: 6
          }}>
            <Icon name="lock" size={14} /> Admin
          </button>
        </div>
      </nav>

      {/* PAGES */}
      <div style={{ paddingTop: 70 }}>
        {page === "home" && <HomePage formations={formations} setPage={setPage} setSelectedFormation={setSelectedFormation} />}
        {page === "formations" && <FormationsPage formations={filteredFormations} allFormations={formations} categories={CATEGORIES} selectedCategory={selectedCategory} setSelectedCategory={setSelectedCategory} setSelectedFormation={(f) => { setSelectedFormation(f); setPage("course"); }} setCartItem={setCartItem} setShowPayment={setShowPayment} />}
        {page === "course" && selectedFormation && <CoursePage formation={selectedFormation} setShowPayment={setShowPayment} setCartItem={setCartItem} setPage={setPage} />}
        {page === "booking" && <BookingPage appointments={appointments} setAppointments={setAppointments} notify={notify} />}
        {page === "contact" && <ContactPage notify={notify} />}
        {page === "admin" && adminLoggedIn && <AdminPage formations={formations} setFormations={setFormations} appointments={appointments} setAppointments={setAppointments} orders={orders} totalRevenue={totalRevenue} notify={notify} adminTab={adminTab} setAdminTab={setAdminTab} />}
      </div>

      {/* PAYMENT MODAL */}
      {showPayment && cartItem && (
        <PaymentModal formation={cartItem} onClose={() => { setShowPayment(false); setCartItem(null); }} onSuccess={(f) => {
          setOrders(prev => [...prev, { id: #${String(prev.length+1).padStart(3,"0")}, client: "Nouveau client", formation: f.title, amount: f.price, date: new Date().toISOString().split("T")[0], status: "payé" }]);
          setShowPayment(false); setCartItem(null);
          notify(🎉 Inscription à "${f.title}" confirmée !);
        }} />
      )}

      {/* ADMIN LOGIN */}
      {showAdminLogin && (
        <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.8)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", backdropFilter: "blur(8px)" }}>
          <div style={{ background: "#13131a", border: "1px solid rgba(255,107,53,0.3)", borderRadius: 20, padding: 40, width: 380, animation: "fadeUp 0.3s ease" }}>
            <div style={{ textAlign: "center", marginBottom: 28 }}>
              <div style={{ width: 56, height: 56, background: "linear-gradient(135deg,#ff6b35,#f7931e)", borderRadius: 16, display: "flex", alignItems: "center", justifyContent: "center", margin: "0 auto 16px" }}><Icon name="lock" size={24} /></div>
              <h2 style={{ fontSize: 22 }}>Espace Administrateur</h2>
              <p style={{ color: "rgba(255,255,255,0.4)", fontSize: 13, marginTop: 6 }}>Mot de passe : <strong style={{ color: "#ff6b35" }}>impact2024</strong></p>
            </div>
            <input type="password" placeholder="Mot de passe admin" value={adminPw} onChange={e => setAdminPw(e.target.value)}
              onKeyDown={e => { if (e.key === "Enter" && adminPw === "impact2024") { setAdminLoggedIn(true); setShowAdminLogin(false); setPage("admin"); setAdminPw(""); notify("Bienvenue, Administrateur !"); } }}
              style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,107,53,0.2)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none", marginBottom: 16 }} />
            <button onClick={() => {
              if (adminPw === "impact2024") { setAdminLoggedIn(true); setShowAdminLogin(false); setPage("admin"); setAdminPw(""); notify("Bienvenue, Administrateur !"); }
              else notify("Mot de passe incorrect", "error");
            }} style={{ width: "100%", background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "14px", borderRadius: 10, fontSize: 15, fontWeight: 600 }}>Connexion</button>
            <button onClick={() => { setShowAdminLogin(false); setAdminPw(""); }} style={{ width: "100%", background: "none", color: "rgba(255,255,255,0.4)", border: "none", padding: "10px", marginTop: 8, fontSize: 13 }}>Annuler</button>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── HOME PAGE ───────────────────────────────────────────────────────────────
function HomePage({ formations, setPage, setSelectedFormation }) {
  const stats = [
    { num: "5000+", label: "Étudiants formés" },
    { num: "98%", label: "Taux de satisfaction" },
    { num: "6", label: "Formations disponibles" },
    { num: "12+", label: "Experts certifiés" },
  ];
  return (
    <div>
      {/* HERO */}
      <div style={{ minHeight: "92vh", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", textAlign: "center", padding: "0 5vw", position: "relative", overflow: "hidden" }}>
        <div style={{ position: "absolute", inset: 0, background: "radial-gradient(ellipse 80% 60% at 50% 0%, rgba(255,107,53,0.12) 0%, transparent 70%)", pointerEvents: "none" }} />
        <div style={{ background: "rgba(255,107,53,0.1)", border: "1px solid rgba(255,107,53,0.3)", borderRadius: 50, padding: "8px 20px", fontSize: 13, color: "#ff6b35", marginBottom: 24, display: "inline-flex", alignItems: "center", gap: 8 }}>
          <Icon name="zap" size={14} /> La formation qui change vraiment les vies
        </div>
        <h1 style={{ fontSize: "clamp(2.8rem,6vw,6rem)", fontWeight: 800, lineHeight: 1.05, letterSpacing: "-0.03em", maxWidth: 900, marginBottom: 24 }}>
          Transformez votre vie avec<br /><span style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e,#ffd700)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>IMPACT ACADEMY</span>
        </h1>
        <p style={{ fontSize: "clamp(1rem,1.5vw,1.2rem)", color: "rgba(255,255,255,0.6)", maxWidth: 600, lineHeight: 1.8, marginBottom: 40 }}>
          Développement personnel, commerce, finance, santé — Des formations conçues par des experts pour des résultats concrets et durables.
        </p>
        <div style={{ display: "flex", gap: 16, flexWrap: "wrap", justifyContent: "center" }}>
          <button onClick={() => setPage("formations")} style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "16px 36px", borderRadius: 12, fontSize: 16, fontWeight: 700, display: "flex", alignItems: "center", gap: 8, transition: "transform 0.2s" }} onMouseOver={e => e.currentTarget.style.transform="translateY(-2px)"} onMouseOut={e => e.currentTarget.style.transform="none"}>
            Découvrir les formations <Icon name="arrow" size={18} />
          </button>
          <button onClick={() => setPage("booking")} style={{ background: "rgba(255,255,255,0.06)", color: "#fff", border: "1px solid rgba(255,255,255,0.15)", padding: "16px 36px", borderRadius: 12, fontSize: 16, fontWeight: 500 }}>
            Réserver un appel gratuit
          </button>
        </div>
        {/* STATS */}
        <div style={{ display: "grid", gridTemplateColumns: "repeat(4,1fr)", gap: 16, maxWidth: 800, width: "100%", marginTop: 80 }}>
          {stats.map((s, i) => (
            <div key={i} style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 16, padding: "20px 16px", textAlign: "center" }}>
              <div style={{ fontSize: "clamp(1.6rem,3vw,2.2rem)", fontWeight: 800, fontFamily: "Syne", background: "linear-gradient(135deg,#ff6b35,#ffd700)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>{s.num}</div>
              <div style={{ fontSize: 12, color: "rgba(255,255,255,0.5)", marginTop: 4 }}>{s.label}</div>
            </div>
          ))}
        </div>
      </div>

      {/* FORMATIONS HIGHLIGHT */}
      <div style={{ padding: "80px 5vw", background: "rgba(255,255,255,0.02)" }}>
        <div style={{ textAlign: "center", marginBottom: 48 }}>
          <div style={{ color: "#ff6b35", fontSize: 13, fontWeight: 600, letterSpacing: "0.15em", textTransform: "uppercase", marginBottom: 12 }}>Nos formations</div>
          <h2 style={{ fontSize: "clamp(2rem,4vw,3rem)", fontWeight: 800 }}>Choisissez votre transformation</h2>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(300px,1fr))", gap: 24 }}>
          {formations.slice(0, 3).map(f => (
            <FormationCard key={f.id} formation={f} onClick={() => { setSelectedFormation(f); setPage("course"); }} />
          ))}
        </div>
        <div style={{ textAlign: "center", marginTop: 40 }}>
          <button onClick={() => setPage("formations")} style={{ background: "none", color: "#ff6b35", border: "1px solid rgba(255,107,53,0.4)", padding: "12px 28px", borderRadius: 10, fontSize: 14, fontWeight: 600 }}>
            Voir toutes les formations →
          </button>
        </div>
      </div>

      {/* WHY US */}
      <div style={{ padding: "80px 5vw" }}>
        <div style={{ textAlign: "center", marginBottom: 48 }}>
          <h2 style={{ fontSize: "clamp(1.8rem,3.5vw,2.8rem)", fontWeight: 800 }}>Pourquoi choisir Impact Academy ?</h2>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(260px,1fr))", gap: 24 }}>
          {[
            { icon: "zap", title: "Méthodes éprouvées", desc: "Des stratégies testées par plus de 5000 étudiants avec des résultats mesurables." },
            { icon: "users", title: "Communauté active", desc: "Rejoignez une communauté de passionnés qui s'entraident et se challengent mutuellement." },
            { icon: "trending", title: "Suivi personnalisé", desc: "Chaque étudiant bénéficie d'un suivi adapté à ses objectifs et son rythme." },
            { icon: "star", title: "Experts certifiés", desc: "Nos formateurs sont des praticiens avec des résultats concrets dans leur domaine." },
          ].map((item, i) => (
            <div key={i} style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 20, padding: "28px 24px" }}>
              <div style={{ width: 48, height: 48, background: "rgba(255,107,53,0.1)", borderRadius: 14, display: "flex", alignItems: "center", justifyContent: "center", color: "#ff6b35", marginBottom: 16 }}><Icon name={item.icon} size={22} /></div>
              <h3 style={{ fontSize: 17, fontWeight: 700, marginBottom: 10 }}>{item.title}</h3>
              <p style={{ fontSize: 14, color: "rgba(255,255,255,0.5)", lineHeight: 1.7 }}>{item.desc}</p>
            </div>
          ))}
        </div>
      </div>

      {/* CTA BANNER */}
      <div style={{ margin: "0 5vw 80px", background: "linear-gradient(135deg,rgba(255,107,53,0.15),rgba(247,147,30,0.1))", border: "1px solid rgba(255,107,53,0.2)", borderRadius: 24, padding: "60px 5%", textAlign: "center" }}>
        <h2 style={{ fontSize: "clamp(1.8rem,3vw,2.6rem)", fontWeight: 800, marginBottom: 16 }}>Prêt à changer de vie ?</h2>
        <p style={{ color: "rgba(255,255,255,0.6)", marginBottom: 32, fontSize: 16 }}>Réservez un appel de découverte gratuit de 30 min avec l'un de nos experts.</p>
        <button onClick={() => setPage("booking")} style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "16px 40px", borderRadius: 12, fontSize: 16, fontWeight: 700 }}>
          Réserver mon appel gratuit
        </button>
      </div>
    </div>
  );
}

// ─── FORMATION CARD ──────────────────────────────────────────────────────────
function FormationCard({ formation: f, onClick }) {
  return (
    <div className="card-hover" onClick={onClick} style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 20, overflow: "hidden", cursor: "pointer" }}>
      <div style={{ position: "relative", height: 200 }}>
        <img src={f.image} alt={f.title} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
        <div style={{ position: "absolute", inset: 0, background: "linear-gradient(to top, rgba(10,10,15,0.8), transparent)" }} />
        <div style={{ position: "absolute", top: 14, left: 14, background: "rgba(255,107,53,0.9)", borderRadius: 6, padding: "4px 10px", fontSize: 11, fontWeight: 600 }}>{f.category}</div>
        <div style={{ position: "absolute", top: 14, right: 14, background: "rgba(0,0,0,0.7)", borderRadius: 6, padding: "4px 10px", fontSize: 11, color: "rgba(255,255,255,0.7)" }}>{f.level}</div>
      </div>
      <div style={{ padding: "20px" }}>
        <h3 style={{ fontSize: 17, fontWeight: 700, marginBottom: 8, lineHeight: 1.3 }}>{f.title}</h3>
        <p style={{ fontSize: 13, color: "rgba(255,255,255,0.5)", marginBottom: 16, lineHeight: 1.6 }}>{f.description.slice(0, 80)}...</p>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
          <div>
            <span style={{ fontSize: 22, fontWeight: 800, color: "#ff6b35" }}>{f.price}€</span>
            <span style={{ fontSize: 13, color: "rgba(255,255,255,0.3)", textDecoration: "line-through", marginLeft: 8 }}>{f.promo}€</span>
          </div>
          <div style={{ fontSize: 12, color: "rgba(255,255,255,0.4)", display: "flex", alignItems: "center", gap: 4 }}>
            <Icon name="users" size={13} /> {f.students.toLocaleString()}
          </div>
        </div>
      </div>
    </div>
  );
}

// ─── FORMATIONS PAGE ─────────────────────────────────────────────────────────
function FormationsPage({ formations, categories, selectedCategory, setSelectedCategory, setSelectedFormation, setCartItem, setShowPayment }) {
  return (
    <div style={{ padding: "48px 5vw" }}>
      <div style={{ marginBottom: 40 }}>
        <div style={{ color: "#ff6b35", fontSize: 13, fontWeight: 600, letterSpacing: "0.15em", textTransform: "uppercase", marginBottom: 10 }}>Catalogue</div>
        <h1 style={{ fontSize: "clamp(2rem,4vw,3rem)", fontWeight: 800, marginBottom: 12 }}>Toutes nos formations</h1>
        <p style={{ color: "rgba(255,255,255,0.5)", fontSize: 15 }}>Des programmes intensifs pour chaque aspect de votre transformation</p>
      </div>
      {/* FILTER */}
      <div style={{ display: "flex", gap: 10, flexWrap: "wrap", marginBottom: 36 }}>
        {categories.map(c => (
          <button key={c} onClick={() => setSelectedCategory(c)} style={{ background: selectedCategory === c ? "linear-gradient(135deg,#ff6b35,#f7931e)" : "rgba(255,255,255,0.05)", color: "#fff", border: selectedCategory === c ? "none" : "1px solid rgba(255,255,255,0.1)", padding: "9px 18px", borderRadius: 50, fontSize: 13, fontWeight: selectedCategory === c ? 700 : 400, transition: "all 0.2s" }}>
            {c}
          </button>
        ))}
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(300px,1fr))", gap: 24 }}>
        {formations.map(f => (
          <div key={f.id} className="card-hover" style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 20, overflow: "hidden", cursor: "pointer" }} onClick={() => setSelectedFormation(f)}>
            <div style={{ position: "relative", height: 200 }}>
              <img src={f.image} alt={f.title} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
              <div style={{ position: "absolute", inset: 0, background: "linear-gradient(to top,rgba(10,10,15,0.8),transparent)" }} />
              <div style={{ position: "absolute", top: 14, left: 14, background: "rgba(255,107,53,0.9)", borderRadius: 6, padding: "4px 10px", fontSize: 11, fontWeight: 600 }}>{f.category}</div>
            </div>
            <div style={{ padding: 20 }}>
              <h3 style={{ fontSize: 17, fontWeight: 700, marginBottom: 8 }}>{f.title}</h3>
              <p style={{ fontSize: 13, color: "rgba(255,255,255,0.5)", marginBottom: 16, lineHeight: 1.6 }}>{f.description.slice(0, 90)}...</p>
              <div style={{ display: "flex", gap: 12, fontSize: 12, color: "rgba(255,255,255,0.4)", marginBottom: 16 }}>
                <span>⏱️ {f.duration}</span><span>📚 {f.modules.length} modules</span><span>👥 {f.students.toLocaleString()}</span>
              </div>
              <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
                <div><span style={{ fontSize: 22, fontWeight: 800, color: "#ff6b35" }}>{f.price}€</span><span style={{ fontSize: 13, color: "rgba(255,255,255,0.3)", textDecoration: "line-through", marginLeft: 8 }}>{f.promo}€</span></div>
                <button onClick={e => { e.stopPropagation(); setCartItem(f); setShowPayment(true); }} style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "9px 18px", borderRadius: 8, fontSize: 13, fontWeight: 700 }}>S'inscrire</button>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// ─── COURSE PAGE ─────────────────────────────────────────────────────────────
function CoursePage({ formation: f, setShowPayment, setCartItem, setPage }) {
  const [activeModule, setActiveModule] = useState(0);
  return (
    <div style={{ padding: "48px 5vw", maxWidth: 1100, margin: "0 auto" }}>
      <button onClick={() => setPage("formations")} style={{ background: "none", color: "rgba(255,255,255,0.5)", border: "none", marginBottom: 24, fontSize: 14, display: "flex", alignItems: "center", gap: 6 }}>← Retour aux formations</button>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 380px", gap: 40, alignItems: "start" }}>
        <div>
          <div style={{ background: "rgba(255,107,53,0.1)", border: "1px solid rgba(255,107,53,0.3)", borderRadius: 6, padding: "5px 12px", fontSize: 12, color: "#ff6b35", display: "inline-block", marginBottom: 16, fontWeight: 600 }}>{f.category}</div>
          <h1 style={{ fontSize: "clamp(1.8rem,4vw,3rem)", fontWeight: 800, lineHeight: 1.1, marginBottom: 20 }}>{f.title}</h1>
          <p style={{ color: "rgba(255,255,255,0.6)", lineHeight: 1.8, fontSize: 16, marginBottom: 32 }}>{f.description}</p>
          <div style={{ display: "flex", gap: 24, flexWrap: "wrap", marginBottom: 40, paddingBottom: 40, borderBottom: "1px solid rgba(255,255,255,0.08)" }}>
            {[["⏱️", f.duration],["📚", ${f.modules.length} modules],["👥", ${f.students.toLocaleString()} étudiants],["🎓", f.level]].map(([ico, val], i) => (
              <div key={i} style={{ display: "flex", alignItems: "center", gap: 8, fontSize: 14, color: "rgba(255,255,255,0.6)" }}>{ico} {val}</div>
            ))}
          </div>
          {/* VIDEO PREVIEW */}
          <div style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 16, overflow: "hidden", marginBottom: 36 }}>
            <div style={{ position: "relative", height: 280, background: url(${f.image}) center/cover, display: "flex", alignItems: "center", justifyContent: "center" }}>
              <div style={{ position: "absolute", inset: 0, background: "rgba(10,10,15,0.5)" }} />
              <div style={{ position: "relative", width: 70, height: 70, background: "linear-gradient(135deg,#ff6b35,#f7931e)", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer" }}>
                <Icon name="play" size={28} />
              </div>
            </div>
            <div style={{ padding: 20 }}>
              <div style={{ fontSize: 13, color: "rgba(255,255,255,0.4)", marginBottom: 4 }}>Aperçu du cours — Module {activeModule + 1}</div>
              <div style={{ fontWeight: 600 }}>{f.modules[activeModule]}</div>
            </div>
          </div>
          {/* MODULES */}
          <h3 style={{ fontSize: 20, fontWeight: 700, marginBottom: 16 }}>Programme complet</h3>
          <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
            {f.modules.map((m, i) => (
              <div key={i} onClick={() => setActiveModule(i)} style={{ display: "flex", alignItems: "center", gap: 14, padding: "14px 18px", background: activeModule === i ? "rgba(255,107,53,0.1)" : "rgba(255,255,255,0.03)", border: activeModule === i ? "1px solid rgba(255,107,53,0.3)" : "1px solid rgba(255,255,255,0.06)", borderRadius: 12, cursor: "pointer", transition: "all 0.2s" }}>
                <div style={{ width: 28, height: 28, background: activeModule === i ? "linear-gradient(135deg,#ff6b35,#f7931e)" : "rgba(255,255,255,0.08)", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 12, fontWeight: 700, flexShrink: 0 }}>{i + 1}</div>
                <span style={{ fontSize: 14, fontWeight: activeModule === i ? 600 : 400 }}>{m}</span>
                <div style={{ marginLeft: "auto" }}><Icon name={i === 0 ? "play" : "lock"} size={14} /></div>
              </div>
            ))}
          </div>
        </div>
        {/* SIDEBAR */}
        <div style={{ position: "sticky", top: 90, background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 24, padding: 28 }}>
          <img src={f.image} alt="" style={{ width: "100%", borderRadius: 14, marginBottom: 20, height: 180, objectFit: "cover" }} />
          <div style={{ textAlign: "center", marginBottom: 20 }}>
            <div style={{ fontSize: 38, fontWeight: 800, color: "#ff6b35" }}>{f.price}€</div>
            <div style={{ fontSize: 14, color: "rgba(255,255,255,0.3)", textDecoration: "line-through" }}>Prix normal : {f.promo}€</div>
            <div style={{ background: "rgba(34,197,94,0.1)", color: "#22c55e", borderRadius: 6, padding: "4px 12px", fontSize: 12, fontWeight: 600, display: "inline-block", marginTop: 8 }}>🔥 -{Math.round((1-f.price/f.promo)*100)}% de réduction</div>
          </div>
          <button onClick={() => { setCartItem(f); setShowPayment(true); }} style={{ width: "100%", background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "16px", borderRadius: 12, fontSize: 16, fontWeight: 700, marginBottom: 14 }}>
            S'inscrire maintenant
          </button>
          <button onClick={() => setPage("booking")} style={{ width: "100%", background: "rgba(255,255,255,0.05)", color: "rgba(255,255,255,0.7)", border: "1px solid rgba(255,255,255,0.1)", padding: "13px", borderRadius: 12, fontSize: 14, fontWeight: 500, marginBottom: 20 }}>
            Parler à un conseiller
          </button>
          <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
            {[["✓","Accès à vie à tous les contenus"],["✓","Certificat de complétion"],["✓","Communauté privée incluse"],["✓","Support par email"],["✓","Garantie satisfait ou remboursé 30j"]].map(([ico, txt], i) => (
              <div key={i} style={{ display: "flex", gap: 10, fontSize: 13, color: "rgba(255,255,255,0.6)" }}>
                <span style={{ color: "#22c55e", fontWeight: 700 }}>{ico}</span>{txt}
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

// ─── BOOKING PAGE ─────────────────────────────────────────────────────────────
function BookingPage({ appointments, setAppointments, notify }) {
  const [form, setForm] = useState({ name: "", email: "", date: "", time: "", type: "Coaching individuel", message: "" });
  const [submitted, setSubmitted] = useState(false);
  const times = ["09:00","10:00","11:00","14:00","15:00","16:00","17:00"];
  const types = ["Coaching individuel","Découverte formation","Suivi programme","Question / Conseil"];

  const handleSubmit = () => {
    if (!form.name || !form.email || !form.date || !form.time) { notify("Veuillez remplir tous les champs", "error"); return; }
    setAppointments(prev => [...prev, { id: prev.length + 1, ...form, status: "en attente" }]);
    setSubmitted(true);
    notify("Rendez-vous réservé avec succès !");
  };

  if (submitted) return (
    <div style={{ minHeight: "80vh", display: "flex", alignItems: "center", justifyContent: "center", padding: "0 5vw" }}>
      <div style={{ textAlign: "center", maxWidth: 500 }}>
        <div style={{ width: 80, height: 80, background: "linear-gradient(135deg,#22c55e,#16a34a)", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", margin: "0 auto 24px" }}><Icon name="check" size={36} /></div>
        <h2 style={{ fontSize: 28, fontWeight: 800, marginBottom: 12 }}>Rendez-vous confirmé !</h2>
        <p style={{ color: "rgba(255,255,255,0.6)", lineHeight: 1.8, marginBottom: 28 }}>Votre demande de rendez-vous a bien été enregistrée. Vous recevrez une confirmation par email sous 24h.</p>
        <div style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 16, padding: 24, textAlign: "left", marginBottom: 28 }}>
          {[["Nom", form.name],["Email", form.email],["Date", form.date],["Heure", form.time],["Type", form.type]].map(([k,v]) => (
            <div key={k} style={{ display: "flex", justifyContent: "space-between", padding: "8px 0", borderBottom: "1px solid rgba(255,255,255,0.05)", fontSize: 14 }}>
              <span style={{ color: "rgba(255,255,255,0.5)" }}>{k}</span><span style={{ fontWeight: 500 }}>{v}</span>
            </div>
          ))}
        </div>
        <button onClick={() => setSubmitted(false)} style={{ background: "rgba(255,255,255,0.06)", color: "#fff", border: "1px solid rgba(255,255,255,0.1)", padding: "12px 28px", borderRadius: 10, fontSize: 14 }}>Prendre un autre RDV</button>
      </div>
    </div>
  );

  return (
    <div style={{ padding: "48px 5vw", maxWidth: 900, margin: "0 auto" }}>
      <div style={{ marginBottom: 48 }}>
        <div style={{ color: "#ff6b35", fontSize: 13, fontWeight: 600, letterSpacing: "0.15em", textTransform: "uppercase", marginBottom: 10 }}>Prise de rendez-vous</div>
        <h1 style={{ fontSize: "clamp(2rem,4vw,3rem)", fontWeight: 800, marginBottom: 12 }}>Réservez votre session</h1>
        <p style={{ color: "rgba(255,255,255,0.5)", fontSize: 15 }}>Un premier appel découverte de 30 min offert. Aucune obligation.</p>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 40 }}>
        <div style={{ display: "flex", flexDirection: "column", gap: 18 }}>
          {[["Votre prénom et nom", "name", "text", "Ex: Sophie Martin"],["Email professionnel", "email", "email", "votre@email.com"]].map(([label, key, type, ph]) => (
            <div key={key}>
              <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.7)", display: "block", marginBottom: 8 }}>{label}</label>
              <input type={type} placeholder={ph} value={form[key]} onChange={e => setForm(p => ({...p, [key]: e.target.value}))}
                style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none" }} />
            </div>
          ))}
          <div>
            <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.7)", display: "block", marginBottom: 8 }}>Type de session</label>
            <select value={form.type} onChange={e => setForm(p => ({...p, type: e.target.value}))} style={{ width: "100%", background: "#1a1a2e", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none" }}>
              {types.map(t => <option key={t}>{t}</option>)}
            </select>
          </div>
          <div>
            <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.7)", display: "block", marginBottom: 8 }}>Message (optionnel)</label>
            <textarea placeholder="Décrivez brièvement votre situation..." value={form.message} onChange={e => setForm(p => ({...p, message: e.target.value}))} rows={4}
              style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 14, outline: "none", resize: "vertical" }} />
          </div>
        </div>
        <div>
          <div>
            <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.7)", display: "block", marginBottom: 8 }}>Choisissez une date</label>
            <input type="date" value={form.date} onChange={e => setForm(p => ({...p, date: e.target.value}))}
              style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none", marginBottom: 20 }} />
          </div>
          <div>
            <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.7)", display: "block", marginBottom: 12 }}>Choisissez un créneau</label>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 10 }}>
              {times.map(t => (
                <button key={t} onClick={() => setForm(p => ({...p, time: t}))} style={{ background: form.time === t ? "linear-gradient(135deg,#ff6b35,#f7931e)" : "rgba(255,255,255,0.05)", color: "#fff", border: form.time === t ? "none" : "1px solid rgba(255,255,255,0.1)", padding: "12px 8px", borderRadius: 10, fontSize: 14, fontWeight: form.time === t ? 700 : 400, transition: "all 0.2s" }}>{t}</button>
              ))}
            </div>
          </div>
          <div style={{ marginTop: 28, background: "rgba(255,107,53,0.08)", border: "1px solid rgba(255,107,53,0.2)", borderRadius: 16, padding: 20 }}>
            <h4 style={{ fontSize: 15, fontWeight: 700, marginBottom: 12, color: "#ff6b35" }}>Ce qui vous attend :</h4>
            {["Évaluation de votre situation actuelle","Définition de vos objectifs","Plan d'action personnalisé","Recommandation de formation adaptée"].map((item, i) => (
              <div key={i} style={{ display: "flex", gap: 10, fontSize: 13, color: "rgba(255,255,255,0.6)", marginBottom: 8 }}>
                <span style={{ color: "#ff6b35" }}>→</span>{item}
              </div>
            ))}
          </div>
          <button onClick={handleSubmit} style={{ width: "100%", background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "16px", borderRadius: 12, fontSize: 16, fontWeight: 700, marginTop: 20 }}>
            Confirmer le rendez-vous
          </button>
        </div>
      </div>
    </div>
  );
}

// ─── PAYMENT MODAL ────────────────────────────────────────────────────────────
function PaymentModal({ formation: f, onClose, onSuccess }) {
  const [step, setStep] = useState(1);
  const [form, setForm] = useState({ name: "", email: "", card: "", expiry: "", cvv: "" });
  const [loading, setLoading] = useState(false);

  const handlePay = () => {
    if (!form.name || !form.email || !form.card || !form.expiry || !form.cvv) return;
    setLoading(true);
    setTimeout(() => { setLoading(false); setStep(3); setTimeout(() => onSuccess(f), 2000); }, 2000);
  };

  return (
    <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.85)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", backdropFilter: "blur(10px)", padding: "0 16px" }}>
      <div style={{ background: "#13131a", border: "1px solid rgba(255,107,53,0.2)", borderRadius: 24, width: "100%", maxWidth: 520, maxHeight: "90vh", overflowY: "auto", padding: "36px", animation: "fadeUp 0.3s ease" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 28 }}>
          <h2 style={{ fontSize: 22, fontWeight: 800 }}>{step === 3 ? "Paiement réussi !" : "Finaliser l'inscription"}</h2>
          {step !== 3 && <button onClick={onClose} style={{ background: "rgba(255,255,255,0.08)", border: "none", color: "#fff", width: 34, height: 34, borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center" }}><Icon name="close" size={16} /></button>}
        </div>

        {step === 3 ? (
          <div style={{ textAlign: "center", padding: "20px 0" }}>
            <div style={{ width: 80, height: 80, background: "linear-gradient(135deg,#22c55e,#16a34a)", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", margin: "0 auto 20px" }}><Icon name="check" size={40} /></div>
            <h3 style={{ fontSize: 22, fontWeight: 800, marginBottom: 12 }}>Inscription confirmée !</h3>
            <p style={{ color: "rgba(255,255,255,0.6)", lineHeight: 1.8 }}>Vous allez recevoir vos accès par email. Bienvenue dans <strong>{f.title}</strong> !</p>
          </div>
        ) : (
          <>
            <div style={{ background: "rgba(255,107,53,0.08)", border: "1px solid rgba(255,107,53,0.15)", borderRadius: 14, padding: 16, marginBottom: 24, display: "flex", justifyContent: "space-between", alignItems: "center" }}>
              <div>
                <div style={{ fontWeight: 700, fontSize: 15 }}>{f.title}</div>
                <div style={{ fontSize: 12, color: "rgba(255,255,255,0.5)", marginTop: 4 }}>{f.duration} • {f.modules.length} modules</div>
              </div>
              <div style={{ fontSize: 28, fontWeight: 800, color: "#ff6b35" }}>{f.price}€</div>
            </div>
            <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
              {[["Prénom et nom complet","name","text","Jean Dupont"],["Email","email","email","jean@email.com"],["Numéro de carte","card","text","1234 5678 9012 3456"]].map(([label, key, type, ph]) => (
                <div key={key}>
                  <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", letterSpacing: "0.08em", display: "block", marginBottom: 6, textTransform: "uppercase" }}>{label}</label>
                  <input type={type} placeholder={ph} value={form[key]} onChange={e => setForm(p => ({...p, [key]: e.target.value}))}
                    style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none" }} />
                </div>
              ))}
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>
                {[["Expiration","expiry","MM/AA"],["CVV","cvv","123"]].map(([label, key, ph]) => (
                  <div key={key}>
                    <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", letterSpacing: "0.08em", display: "block", marginBottom: 6, textTransform: "uppercase" }}>{label}</label>
                    <input placeholder={ph} value={form[key]} onChange={e => setForm(p => ({...p, [key]: e.target.value}))}
                      style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none" }} />
                  </div>
                ))}
              </div>
            </div>
            <div style={{ display: "flex", alignItems: "center", gap: 8, margin: "16px 0", fontSize: 12, color: "rgba(255,255,255,0.4)" }}>
              <Icon name="lock" size={13} /> Paiement 100% sécurisé — Cryptage SSL 256 bits
            </div>
            <button onClick={handlePay} disabled={loading} style={{ width: "100%", background: loading ? "rgba(255,107,53,0.5)" : "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "16px", borderRadius: 12, fontSize: 16, fontWeight: 700, display: "flex", alignItems: "center", justifyContent: "center", gap: 10 }}>
              {loading ? <><span style={{ width: 20, height: 20, border: "2px solid rgba(255,255,255,0.3)", borderTop: "2px solid #fff", borderRadius: "50%", animation: "spin 0.8s linear infinite", display: "inline-block" }} />Traitement en cours...</> : Payer ${f.price}€}
            </button>
            <p style={{ fontSize: 12, color: "rgba(255,255,255,0.3)", textAlign: "center", marginTop: 14 }}>Garantie satisfait ou remboursé 30 jours</p>
          </>
        )}
      </div>
    </div>
  );
}

// ─── CONTACT PAGE ─────────────────────────────────────────────────────────────
function ContactPage({ notify }) {
  const [form, setForm] = useState({ name: "", email: "", subject: "", message: "" });
  const handleSubmit = () => {
    if (!form.name || !form.email || !form.message) { notify("Veuillez remplir tous les champs", "error"); return; }
    notify("Message envoyé ! Nous répondons sous 24h."); setForm({ name: "", email: "", subject: "", message: "" });
  };
  return (
    <div style={{ padding: "48px 5vw", maxWidth: 900, margin: "0 auto" }}>
      <div style={{ marginBottom: 48 }}>
        <div style={{ color: "#ff6b35", fontSize: 13, fontWeight: 600, letterSpacing: "0.15em", textTransform: "uppercase", marginBottom: 10 }}>Nous contacter</div>
        <h1 style={{ fontSize: "clamp(2rem,4vw,3rem)", fontWeight: 800 }}>Une question ? Écrivez-nous</h1>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1.5fr", gap: 48 }}>
        <div style={{ display: "flex", flexDirection: "column", gap: 24 }}>
          {[["📧","Email","contact@impactacademy.fr"],["📞","Téléphone","+33 1 23 45 67 89"],["📍","Adresse","Paris, France"],["⏰","Disponibilité","Lun-Ven 9h–18h"]].map(([ico, label, val], i) => (
            <div key={i} style={{ display: "flex", gap: 16, alignItems: "flex-start" }}>
              <div style={{ fontSize: 22 }}>{ico}</div>
              <div><div style={{ fontSize: 12, color: "#ff6b35", fontWeight: 600, letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: 4 }}>{label}</div><div style={{ fontSize: 15, color: "rgba(255,255,255,0.7)" }}>{val}</div></div>
            </div>
          ))}
        </div>
        <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
          {[["Nom complet","name","text","Votre nom"],["Email","email","email","votre@email.com"],["Sujet","subject","text","Objet de votre message"]].map(([label, key, type, ph]) => (
            <div key={key}>
              <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.6)", display: "block", marginBottom: 8 }}>{label}</label>
              <input type={type} placeholder={ph} value={form[key]} onChange={e => setForm(p => ({...p, [key]: e.target.value}))}
                style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 15, outline: "none" }} />
            </div>
          ))}
          <div>
            <label style={{ fontSize: 13, fontWeight: 600, color: "rgba(255,255,255,0.6)", display: "block", marginBottom: 8 }}>Message</label>
            <textarea placeholder="Votre message..." value={form.message} onChange={e => setForm(p => ({...p, message: e.target.value}))} rows={5}
              style={{ width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "12px 16px", borderRadius: 10, fontSize: 14, outline: "none", resize: "vertical" }} />
          </div>
          <button onClick={handleSubmit} style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "15px", borderRadius: 12, fontSize: 15, fontWeight: 700 }}>Envoyer le message</button>
        </div>
      </div>
    </div>
  );
}

// ─── ADMIN PAGE ───────────────────────────────────────────────────────────────
function AdminPage({ formations, setFormations, appointments, setAppointments, orders, totalRevenue, notify, adminTab, setAdminTab }) {
  const [editFormation, setEditFormation] = useState(null);
  const [showAddFormation, setShowAddFormation] = useState(false);

  const tabs = [
    { id: "dashboard", label: "Tableau de bord", icon: "dashboard" },
    { id: "formations", label: "Formations", icon: "book" },
    { id: "appointments", label: "Rendez-vous", icon: "calendar" },
    { id: "orders", label: "Paiements", icon: "credit" },
    { id: "settings", label: "Paramètres", icon: "settings" },
  ];

  return (
    <div style={{ display: "flex", minHeight: "calc(100vh - 70px)" }}>
      {/* SIDEBAR */}
      <div style={{ width: 240, background: "rgba(255,255,255,0.02)", borderRight: "1px solid rgba(255,255,255,0.06)", padding: "28px 16px", flexShrink: 0 }}>
        <div style={{ fontSize: 11, fontWeight: 700, color: "rgba(255,255,255,0.3)", letterSpacing: "0.15em", textTransform: "uppercase", marginBottom: 16, paddingLeft: 12 }}>Administration</div>
        <div style={{ display: "flex", flexDirection: "column", gap: 4 }}>
          {tabs.map(t => (
            <button key={t.id} onClick={() => setAdminTab(t.id)} style={{ display: "flex", alignItems: "center", gap: 12, padding: "12px 14px", borderRadius: 10, background: adminTab === t.id ? "rgba(255,107,53,0.15)" : "none", color: adminTab === t.id ? "#ff6b35" : "rgba(255,255,255,0.55)", border: adminTab === t.id ? "1px solid rgba(255,107,53,0.25)" : "1px solid transparent", fontSize: 14, fontWeight: adminTab === t.id ? 600 : 400, textAlign: "left", transition: "all 0.2s", width: "100%" }}>
              <Icon name={t.icon} size={16} /> {t.label}
            </button>
          ))}
        </div>
      </div>

      {/* CONTENT */}
      <div style={{ flex: 1, padding: "32px 36px", overflowY: "auto" }}>
        {adminTab === "dashboard" && <AdminDashboard formations={formations} appointments={appointments} orders={orders} totalRevenue={totalRevenue} />}
        {adminTab === "formations" && <AdminFormations formations={formations} setFormations={setFormations} notify={notify} editFormation={editFormation} setEditFormation={setEditFormation} showAddFormation={showAddFormation} setShowAddFormation={setShowAddFormation} />}
        {adminTab === "appointments" && <AdminAppointments appointments={appointments} setAppointments={setAppointments} notify={notify} />}
        {adminTab === "orders" && <AdminOrders orders={orders} totalRevenue={totalRevenue} />}
        {adminTab === "settings" && <AdminSettings notify={notify} />}
      </div>
    </div>
  );
}

function AdminDashboard({ formations, appointments, orders, totalRevenue }) {
  const stats = [
    { label: "Chiffre d'affaires", value: ${totalRevenue.toLocaleString()}€, icon: "trending", color: "#22c55e" },
    { label: "Formations actives", value: formations.length, icon: "book", color: "#ff6b35" },
    { label: "RDV ce mois", value: appointments.length, icon: "calendar", color: "#8b5cf6" },
    { label: "Commandes totales", value: orders.length, icon: "credit", color: "#f59e0b" },
  ];
  return (
    <div>
      <h2 style={{ fontSize: 26, fontWeight: 800, marginBottom: 8 }}>Tableau de bord</h2>
      <p style={{ color: "rgba(255,255,255,0.4)", marginBottom: 32, fontSize: 14 }}>Vue d'ensemble de votre académie</p>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4,1fr)", gap: 20, marginBottom: 40 }}>
        {stats.map((s, i) => (
          <div key={i} style={{ background: "rgba(255,255,255,0.04)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 16, padding: "22px 20px" }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 12 }}>
              <div style={{ fontSize: 12, color: "rgba(255,255,255,0.4)", fontWeight: 500 }}>{s.label}</div>
              <div style={{ width: 36, height: 36, background: ${s.color}18, borderRadius: 10, display: "flex", alignItems: "center", justifyContent: "center", color: s.color }}><Icon name={s.icon} size={16} /></div>
            </div>
            <div style={{ fontSize: 30, fontWeight: 800, color: s.color }}>{s.value}</div>
          </div>
        ))}
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 24 }}>
        <div style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 16, padding: 24 }}>
          <h3 style={{ fontWeight: 700, marginBottom: 16, fontSize: 16 }}>Dernières commandes</h3>
          {orders.slice(-4).reverse().map((o, i) => (
            <div key={i} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px 0", borderBottom: "1px solid rgba(255,255,255,0.05)", fontSize: 13 }}>
              <div><div style={{ fontWeight: 500 }}>{o.client}</div><div style={{ color: "rgba(255,255,255,0.4)", fontSize: 12 }}>{o.formation.slice(0, 25)}...</div></div>
              <div style={{ textAlign: "right" }}><div style={{ fontWeight: 700, color: "#22c55e" }}>{o.amount}€</div><div style={{ fontSize: 11, color: "rgba(255,255,255,0.3)" }}>{o.date}</div></div>
            </div>
          ))}
        </div>
        <div style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 16, padding: 24 }}>
          <h3 style={{ fontWeight: 700, marginBottom: 16, fontSize: 16 }}>Prochains rendez-vous</h3>
          {appointments.slice(0, 4).map((a, i) => (
            <div key={i} style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px 0", borderBottom: "1px solid rgba(255,255,255,0.05)", fontSize: 13 }}>
              <div><div style={{ fontWeight: 500 }}>{a.name}</div><div style={{ color: "rgba(255,255,255,0.4)", fontSize: 12 }}>{a.type}</div></div>
              <div style={{ textAlign: "right" }}><div style={{ fontSize: 12 }}>{a.date}</div><div style={{ fontSize: 11, color: "#ff6b35" }}>{a.time}</div></div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

function AdminFormations({ formations, setFormations, notify, editFormation, setEditFormation, showAddFormation, setShowAddFormation }) {
  const [newForm, setNewForm] = useState({ title: "", category: "Développement Personnel", price: "", promo: "", duration: "", level: "Débutant", description: "", image: "", modules: [""] });

  const addModule = () => setNewForm(p => ({ ...p, modules: [...p.modules, ""] }));
  const updateModule = (i, val) => setNewForm(p => { const m = [...p.modules]; m[i] = val; return { ...p, modules: m }; });

  const handleAdd = () => {
    if (!newForm.title || !newForm.price || !newForm.description) { notify("Remplissez les champs obligatoires", "error"); return; }
    const formation = { ...newForm, id: Date.now(), price: +newForm.price, promo: +newForm.promo || +newForm.price * 2, students: 0, modules: newForm.modules.filter(Boolean), image: newForm.image || "https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=600&q=80" };
    setFormations(p => [...p, formation]);
    setShowAddFormation(false);
    setNewForm({ title: "", category: "Développement Personnel", price: "", promo: "", duration: "", level: "Débutant", description: "", image: "", modules: [""] });
    notify("Formation ajoutée avec succès !");
  };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 28 }}>
        <div><h2 style={{ fontSize: 24, fontWeight: 800 }}>Formations</h2><p style={{ color: "rgba(255,255,255,0.4)", fontSize: 14, marginTop: 4 }}>{formations.length} formations actives</p></div>
        <button onClick={() => setShowAddFormation(true)} style={{ background: "linear-gradient(135deg,#ff6b35,#f7931e)", color: "#fff", border: "none", padding: "11px 20px", borderRadius: 10, fontSize: 14, fontWeight: 700, display: "flex", alignItems: "center", gap: 8 }}>
          <Icon name="plus" size={16} /> Nouvelle formation
        </button>
      </div>

      {showAddFormation && (
        <div style={{ background: "rgba(255,107,53,0.05)", border: "1px solid rgba(255,107,53,0.2)", borderRadius: 18, padding: 28, marginBottom: 28 }}>
          <h3 style={{ fontWeight: 700, marginBottom: 20, fontSize: 17 }}>Ajouter une formation</h3>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
            {[["Titre *","title","Nom de la formation"],["Prix (€) *","price","97"],["Prix barré (€)","promo","197"],["Durée","duration","6 semaines"]].map(([label, key, ph]) => (
              <div key={key}>
                <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", display: "block", marginBottom: 6 }}>{label}</label>
                <input placeholder={ph} value={newForm[key]} onChange={e => setNewForm(p => ({...p, [key]: e.target.value}))}
                  style={{ width: "100%", background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "10px 14px", borderRadius: 8, fontSize: 14, outline: "none" }} />
              </div>
            ))}
            <div>
              <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", display: "block", marginBottom: 6 }}>Catégorie</label>
              <select value={newForm.category} onChange={e => setNewForm(p => ({...p, category: e.target.value}))} style={{ width: "100%", background: "#1a1a2e", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "10px 14px", borderRadius: 8, fontSize: 14, outline: "none" }}>
                {["Développement Personnel","Commerce & Business","Finance & Investissement","Santé & Énergie"].map(c => <option key={c}>{c}</option>)}
              </select>
            </div>
            <div>
              <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", display: "block", marginBottom: 6 }}>Niveau</label>
              <select value={newForm.level} onChange={e => setNewForm(p => ({...p, level: e.target.value}))} style={{ width: "100%", background: "#1a1a2e", border: "1px solid rgba(255,255,255,0.1)", color: "#fff", padding: "10px 14px", borderRadius: 8, fontSize: 14, outline: "none" }}>
                {["Débutant","Intermédiaire","Avancé","Tous niveaux"].map(l => <option key={l}>{l}</option>)}
              </select>
            </div>
          </div>
          <div style={{ marginTop: 16 }}>
            <label style={{ fontSize: 12, fontWeight: 600, color: "rgba(255,255,255,0.5)", display: "block"
