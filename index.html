import { useState } from "react";
import {
  AreaChart,
  Area,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  ResponsiveContainer,
} from "recharts";
import {
  LayoutDashboard,
  ShoppingBag,
  FileText,
  Settings,
  UploadCloud,
  TrendingUp,
  TrendingDown,
  AlertTriangle,
  Lightbulb,
  Sparkles,
  Lock,
  Loader2,
  Store,
} from "lucide-react";

// ---------- mock data ----------

const revenue7d = [
  { dia: "Seg", valor: 1120 },
  { dia: "Ter", valor: 980 },
  { dia: "Qua", valor: 1240 },
  { dia: "Qui", valor: 1310 },
  { dia: "Sex", valor: 1640 },
  { dia: "Sáb", valor: 1890 },
  { dia: "Dom", valor: 760 },
];

const weekdayPattern = [1, 0.85, 0.9, 0.95, 1.15, 1.45, 1.25];
const revenue30d = Array.from({ length: 30 }, (_, i) => {
  const weekdayIndex = i % 7;
  const trend = 1 + i * 0.01;
  const base = 1000 * weekdayPattern[weekdayIndex] * trend;
  const noise = Math.sin(i * 1.7) * 60;
  return { dia: `${i + 1}`, valor: Math.round(base + noise) };
});

const total7 = revenue7d.reduce((s, d) => s + d.valor, 0);
const total30 = revenue30d.reduce((s, d) => s + d.valor, 0);
const ticketMedio7 = 23.9;
const ticketMedio30 = 24.8;
const pedidos7 = Math.round(total7 / ticketMedio7);
const pedidos30 = Math.round(total30 / ticketMedio30);
const produtos7 = Math.round(pedidos7 * 1.1);
const produtos30 = Math.round(pedidos30 * 1.15);

const topProdutos = [
  { nome: "Pão Francês", qtd7: 650, valor7: 2150, qtd30: 2800, valor30: 9200 },
  { nome: "Bolo de Chocolate", qtd7: 95, valor7: 1580, qtd30: 410, valor30: 6750 },
  { nome: "Café Especial", qtd7: 310, valor7: 1260, qtd30: 1350, valor30: 5400 },
  { nome: "Pão de Queijo", qtd7: 480, valor7: 960, qtd30: 2050, valor30: 4100 },
  { nome: "Croissant", qtd7: 150, valor7: 750, qtd30: 640, valor30: 3200 },
];

const insightsBase = [
  {
    id: 1,
    categoria: "oportunidade",
    icon: Lightbulb,
    titulo: "Pão de queijo vende mais às sextas",
    texto:
      "Nas últimas 4 semanas, as vendas de pão de queijo cresceram 32% nas sextas-feiras. Vale aumentar a produção nesse dia para não perder vendas.",
  },
  {
    id: 2,
    categoria: "alerta",
    icon: AlertTriangle,
    titulo: "Torta de frango em queda",
    texto:
      "As vendas de torta de frango caíram 18% nas últimas duas semanas. Pode ser hora de revisar o preço ou conferir a qualidade do produto.",
  },
  {
    id: 3,
    categoria: "tendencia",
    icon: TrendingUp,
    titulo: "Combos aumentaram o ticket médio",
    texto:
      "Desde que os combos de café com pão começaram, o ticket médio subiu R$ 3,20. Eles estão funcionando bem — considere criar mais opções.",
  },
  {
    id: 4,
    categoria: "oportunidade",
    icon: Lightbulb,
    titulo: "Movimento fraco no meio da tarde",
    texto:
      'O movimento cai bastante entre 14h e 16h. Uma promoção de "tarde do café" nesse horário pode atrair mais clientes.',
  },
];

const novoInsight = {
  id: 5,
  categoria: "tendencia",
  icon: Sparkles,
  titulo: "Novo padrão identificado",
  texto:
    "Clientes que voltam pela 2ª vez na semana gastam, em média, 15% mais por visita. Um cartão fidelidade simples pode aumentar esse retorno.",
};

const categoriaInfo = {
  oportunidade: { label: "Oportunidade", color: "#D89A2E" },
  alerta: { label: "Atenção", color: "#DE5B3E" },
  tendencia: { label: "Tendência", color: "#2F8F5B" },
};

const formatBRL = (value) =>
  `R$ ${value.toLocaleString("pt-BR", { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;

// ---------- small components ----------

function StampOverlay({ label = "Acesso restrito ao dono" }) {
  return (
    <div
      className="absolute inset-0 z-10 flex items-center justify-center rounded-2xl"
      style={{ backdropFilter: "blur(5px)", background: "rgba(239, 244, 236, 0.6)" }}
    >
      <div className="stamp-badge">
        <Lock size={14} style={{ marginRight: 6, flexShrink: 0 }} />
        {label}
      </div>
    </div>
  );
}

function NavItem({ icon: Icon, label, active }) {
  return (
    <button
      type="button"
      className="flex items-center gap-3 w-full px-3 py-2.5 rounded-lg text-sm transition-colors focus-visible:outline-none focus-visible:ring-2"
      style={{
        fontFamily: "'Inter', sans-serif",
        color: active ? "#1C2A20" : "#5C6B5E",
        background: active ? "rgba(47,143,91,0.12)" : "transparent",
        fontWeight: active ? 600 : 500,
      }}
    >
      <Icon size={18} />
      {label}
    </button>
  );
}

function Pill({ options, value, onChange }) {
  return (
    <div className="inline-flex rounded-full p-1 bg-white" style={{ border: "1px solid #D8E1D3" }}>
      {options.map((opt) => (
        <button
          key={opt.value}
          type="button"
          onClick={() => onChange(opt.value)}
          className="rounded-full px-3 py-1.5 text-xs font-medium transition-colors focus-visible:outline-none focus-visible:ring-2"
          style={{
            fontFamily: "'Space Grotesk', sans-serif",
            background: value === opt.value ? "#1C2A20" : "transparent",
            color: value === opt.value ? "#fff" : "#5C6B5E",
          }}
        >
          {opt.label}
        </button>
      ))}
    </div>
  );
}

function KpiCard({ label, value, trend, trendLabel, restricted }) {
  return (
    <div className="relative rounded-2xl p-5 bg-white overflow-hidden" style={{ border: "1px solid #D8E1D3" }}>
      {restricted && <StampOverlay />}
      <p
        className="text-xs uppercase"
        style={{ color: "#5C6B5E", fontFamily: "'Space Grotesk', sans-serif", letterSpacing: "0.08em" }}
      >
        {label}
      </p>
      <p
        className="mt-2 text-2xl font-semibold"
        style={{ fontFamily: "'JetBrains Mono', monospace", color: "#1C2A20" }}
      >
        {value}
      </p>
      {trend != null && (
        <div className="mt-2 flex items-center gap-1 text-xs">
          {trend >= 0 ? (
            <TrendingUp size={14} style={{ color: "#2F8F5B" }} />
          ) : (
            <TrendingDown size={14} style={{ color: "#DE5B3E" }} />
          )}
          <span style={{ fontFamily: "'JetBrains Mono', monospace", color: trend >= 0 ? "#2F8F5B" : "#DE5B3E" }}>
            {trend >= 0 ? "+" : ""}
            {trend}%
          </span>
          <span style={{ color: "#5C6B5E" }}>{trendLabel}</span>
        </div>
      )}
    </div>
  );
}

function ProdutosRanking({ produtos, role, period }) {
  const getValue = (p) => {
    if (role === "dono") return period === "7d" ? p.valor7 : p.valor30;
    return period === "7d" ? p.qtd7 : p.qtd30;
  };
  const max = Math.max(...produtos.map(getValue));
  return (
    <div className="flex flex-col gap-3">
      {produtos.map((p, idx) => {
        const val = getValue(p);
        const widthPct = (val / max) * 100;
        return (
          <div key={p.nome}>
            <div className="flex items-baseline justify-between mb-1 gap-2">
              <span className="text-sm" style={{ color: "#1C2A20" }}>
                <span
                  style={{ color: "#5C6B5E", fontFamily: "'JetBrains Mono', monospace", marginRight: 8 }}
                >
                  {String(idx + 1).padStart(2, "0")}
                </span>
                {p.nome}
              </span>
              <span
                className="text-sm shrink-0"
                style={{ fontFamily: "'JetBrains Mono', monospace", color: "#5C6B5E" }}
              >
                {role === "dono" ? formatBRL(val) : `${val} un.`}
              </span>
            </div>
            <div className="h-2 rounded-full overflow-hidden" style={{ background: "#E3E9DF" }}>
              <div className="h-full rounded-full" style={{ width: `${widthPct}%`, background: "#2F8F5B" }} />
            </div>
          </div>
        );
      })}
    </div>
  );
}

function InsightCard({ insight, isNew }) {
  const info = categoriaInfo[insight.categoria];
  const Icon = insight.icon;
  return (
    <div
      className={`rounded-2xl p-5 bg-white ${isNew ? "insight-novo" : ""}`}
      style={{ border: "1px solid #D8E1D3" }}
    >
      <div className="flex items-center justify-between mb-3">
        <span
          className="inline-flex items-center gap-1.5 text-xs font-semibold px-2.5 py-1 rounded-full"
          style={{ color: info.color, background: `${info.color}1A`, fontFamily: "'Space Grotesk', sans-serif" }}
        >
          <Icon size={13} />
          {info.label}
        </span>
        {isNew && (
          <span
            className="text-xs font-semibold px-2 py-0.5 rounded-full"
            style={{ color: "#fff", background: "#1C2A20", fontFamily: "'Space Grotesk', sans-serif" }}
          >
            Novo
          </span>
        )}
      </div>
      <h4 className="text-sm font-semibold mb-1.5" style={{ color: "#1C2A20", fontFamily: "'Space Grotesk', sans-serif" }}>
        {insight.titulo}
      </h4>
      <p className="text-sm leading-relaxed" style={{ color: "#465047" }}>
        {insight.texto}
      </p>
    </div>
  );
}

// ---------- main component ----------

export default function InsightPMEDashboard() {
  const [role, setRole] = useState("dono");
  const [period, setPeriod] = useState("30d");
  const [uploading, setUploading] = useState(false);
  const [showNovo, setShowNovo] = useState(false);

  const chartData = period === "7d" ? revenue7d : revenue30d;
  const faturamento = period === "7d" ? total7 : total30;
  const ticketMedio = period === "7d" ? ticketMedio7 : ticketMedio30;
  const pedidos = period === "7d" ? pedidos7 : pedidos30;
  const produtosVendidos = period === "7d" ? produtos7 : produtos30;
  const trend = period === "7d" ? 8 : 12;
  const trendLabel = period === "7d" ? "vs. semana anterior" : "vs. mês anterior";
  const periodoTexto = period === "7d" ? "nos últimos 7 dias" : "nos últimos 30 dias";

  const insights = showNovo ? [novoInsight, ...insightsBase] : insightsBase;

  const handleUpload = () => {
    if (uploading) return;
    setUploading(true);
    setShowNovo(false);
    setTimeout(() => {
      setUploading(false);
      setShowNovo(true);
    }, 2200);
  };

  return (
    <div className="ipme-root min-h-screen w-full" style={{ background: "#EFF4EC", fontFamily: "'Inter', sans-serif" }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;600&display=swap');

        .ipme-root {
          background-image: repeating-linear-gradient(to bottom, transparent, transparent 27px, rgba(91,107,94,0.05) 28px);
        }
        .stamp-badge {
          position: relative;
          display: inline-flex;
          align-items: center;
          border: 2.5px solid #DE5B3E;
          color: #DE5B3E;
          font-family: 'Space Grotesk', sans-serif;
          font-weight: 700;
          letter-spacing: 0.06em;
          font-size: 0.72rem;
          padding: 8px 14px;
          border-radius: 4px;
          transform: rotate(-7deg);
          background: rgba(255,255,255,0.55);
          text-transform: uppercase;
          text-align: center;
        }
        .stamp-badge::after {
          content: '';
          position: absolute;
          inset: -4px;
          border: 1px solid #DE5B3E;
          border-radius: 4px;
          opacity: 0.45;
        }
        @keyframes fadeInUp {
          from { opacity: 0; transform: translateY(10px); }
          to { opacity: 1; transform: translateY(0); }
        }
        .insight-novo {
          animation: fadeInUp 0.5s ease-out;
          box-shadow: 0 0 0 2px rgba(47,143,91,0.3);
        }
        @media (prefers-reduced-motion: reduce) {
          .insight-novo { animation: none; }
          * { transition: none !important; }
        }
      `}</style>

      <div className="flex">
        {/* Sidebar */}
        <aside
          className="hidden md:flex md:flex-col w-60 shrink-0 p-5 gap-1 min-h-screen"
          style={{ borderRight: "1px solid #D8E1D3" }}
        >
          <div className="flex items-center gap-2 px-3 mb-6">
            <div
              className="flex items-center justify-center w-8 h-8 rounded-lg shrink-0"
              style={{ background: "#1C2A20" }}
            >
              <Store size={16} color="#fff" />
            </div>
            <p style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "1.05rem" }}>
              <span style={{ color: "#1C2A20" }}>Insight</span>
              <span style={{ color: "#2F8F5B" }}>PME</span>
            </p>
          </div>
          <NavItem icon={LayoutDashboard} label="Dashboard" active />
          <NavItem icon={ShoppingBag} label="Vendas" />
          <NavItem icon={FileText} label="Relatórios" />
          <NavItem icon={Settings} label="Configurações" />
          <div className="mt-auto px-3 pt-4 text-xs" style={{ color: "#5C6B5E" }}>
            Padaria Estrela
          </div>
        </aside>

        {/* Main */}
        <main className="flex-1 p-4 sm:p-6 lg:p-8 max-w-6xl mx-auto w-full">
          {/* Header */}
          <header className="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between mb-6">
            <div>
              <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "1.4rem", color: "#1C2A20" }}>
                Olá, Marcos 👋
              </h1>
              <p className="text-sm mt-1" style={{ color: "#5C6B5E" }}>
                Aqui está como a Padaria Estrela foi {periodoTexto}.
              </p>
            </div>
            <div className="flex flex-wrap items-center gap-3">
              <Pill
                options={[{ value: "dono", label: "Dono" }, { value: "funcionario", label: "Funcionário" }]}
                value={role}
                onChange={setRole}
              />
              <Pill
                options={[{ value: "7d", label: "7 dias" }, { value: "30d", label: "30 dias" }]}
                value={period}
                onChange={setPeriod}
              />
              <button
                type="button"
                onClick={handleUpload}
                disabled={uploading}
                className="inline-flex items-center gap-2 rounded-full px-4 py-2 text-sm font-semibold focus-visible:outline-none focus-visible:ring-2"
                style={{ background: "#1C2A20", color: "#fff", fontFamily: "'Space Grotesk', sans-serif", opacity: uploading ? 0.85 : 1 }}
              >
                {uploading ? <Loader2 size={16} className="animate-spin" /> : <UploadCloud size={16} />}
                {uploading ? "Analisando com IA..." : "Enviar planilha"}
              </button>
            </div>
          </header>

          {/* KPIs */}
          <section className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
            <KpiCard label="Faturamento" value={formatBRL(faturamento)} trend={trend} trendLabel={trendLabel} restricted={role === "funcionario"} />
            <KpiCard label="Ticket médio" value={formatBRL(ticketMedio)} restricted={role === "funcionario"} />
            <KpiCard label="Pedidos" value={pedidos.toLocaleString("pt-BR")} />
            <KpiCard label="Produtos vendidos" value={produtosVendidos.toLocaleString("pt-BR")} />
          </section>

          {/* Chart + ranking */}
          <section className="grid grid-cols-1 lg:grid-cols-3 gap-4 mb-8">
            <div className="relative lg:col-span-2 rounded-2xl p-5 bg-white overflow-hidden" style={{ border: "1px solid #D8E1D3" }}>
              {role === "funcionario" && <StampOverlay />}
              <h3 className="text-sm font-semibold mb-4" style={{ fontFamily: "'Space Grotesk', sans-serif", color: "#1C2A20" }}>
                Faturamento no período
              </h3>
              <ResponsiveContainer width="100%" height={240}>
                <AreaChart data={chartData} margin={{ top: 8, right: 8, left: 0, bottom: 0 }}>
                  <defs>
                    <linearGradient id="revenueFill" x1="0" y1="0" x2="0" y2="1">
                      <stop offset="0%" stopColor="#2F8F5B" stopOpacity={0.35} />
                      <stop offset="100%" stopColor="#2F8F5B" stopOpacity={0} />
                    </linearGradient>
                  </defs>
                  <CartesianGrid stroke="#D8E1D3" vertical={false} />
                  <XAxis
                    dataKey="dia"
                    tick={{ fontSize: 11, fill: "#5C6B5E" }}
                    axisLine={{ stroke: "#D8E1D3" }}
                    tickLine={false}
                    interval={period === "30d" ? 3 : 0}
                  />
                  <YAxis
                    tick={{ fontSize: 11, fill: "#5C6B5E" }}
                    axisLine={false}
                    tickLine={false}
                    width={48}
                    tickFormatter={(v) => `${v}`}
                  />
                  <Tooltip
                    contentStyle={{ borderRadius: 12, border: "1px solid #D8E1D3", fontSize: 12 }}
                    formatter={(value) => [formatBRL(value), "Faturamento"]}
                    labelFormatter={(label) => (period === "7d" ? label : `Dia ${label}`)}
                  />
                  <Area type="monotone" dataKey="valor" stroke="#2F8F5B" strokeWidth={2.5} fill="url(#revenueFill)" />
                </AreaChart>
              </ResponsiveContainer>
            </div>

            <div className="lg:col-span-1 rounded-2xl p-5 bg-white" style={{ border: "1px solid #D8E1D3" }}>
              <h3 className="text-sm font-semibold mb-4" style={{ fontFamily: "'Space Grotesk', sans-serif", color: "#1C2A20" }}>
                Produtos mais vendidos
              </h3>
              <ProdutosRanking produtos={topProdutos} role={role} period={period} />
            </div>
          </section>

          {/* Insights */}
          <section className="relative">
            {role === "funcionario" && <StampOverlay label="Relatório visível apenas para o dono" />}
            <div className="flex items-center gap-2 mb-4">
              <Sparkles size={18} style={{ color: "#2F8F5B" }} />
              <h3 className="text-base font-semibold" style={{ fontFamily: "'Space Grotesk', sans-serif", color: "#1C2A20" }}>
                Insights da IA
              </h3>
            </div>
            <p className="text-sm leading-relaxed mb-5" style={{ color: "#465047" }}>
              Em resumo: a padaria faturou {formatBRL(faturamento)} {periodoTexto}, um crescimento de {trend}% {trendLabel}.
              O pão francês continua sendo o produto que mais vende, e os combos de café estão ajudando a aumentar o
              valor médio de cada venda.
            </p>
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
              {insights.map((insight) => (
                <InsightCard key={insight.id} insight={insight} isNew={showNovo && insight.id === novoInsight.id} />
              ))}
            </div>
          </section>
        </main>
      </div>
    </div>
  );
}
