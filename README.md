# Penney-stockscanner
penny stock moves
import streamlit as st
import yfinance as yf
import pandas as pd
from datetime import datetime

st.set_page_config(page_title="Penny Setup Scanner", page_icon="📈", layout="wide")

st.title("📈 Penny / Micro Setup Scanner")
st.caption("Educational tool only — ranks low-priced stocks by volume, gap, and recent news. Not financial advice. High risk of loss.")

TICKERS = [
    "SNDL", "PLUG", "FCEL", "SOFI", "NIO", "RIOT", "MARA", "BITF", "CLSK",
    "GPRO", "BB", "SENS", "SPCE", "RKLB", "ASTS", "JOBY", "ACHR", "FUBO",
    "TLRY", "CGC", "ACB", "UUUU", "DNN", "GSAT", "PHUN", "BBAI", "SOUN",
    "OPEN", "UPST", "AFRM", "HOOD", "DKNG", "PENN", "CRSP", "EDIT", "NTLA",
    "BEAM", "WULF", "CIFR", "BTBT", "HUT", "XPEV", "LI", "NOK", "GME", "AMC"
]

def get_data(ticker):
    try:
        tk = yf.Ticker(ticker)
        info = tk.info or {}
        hist = tk.history(period="1mo")
        if hist.empty or len(hist) < 6:
            return None

        price = info.get("currentPrice") or info.get("regularMarketPrice") or float(hist["Close"].iloc[-1])
        prev_close = info.get("previousClose") or float(hist["Close"].iloc[-2])
        avg_vol = info.get("averageVolume") or float(hist["Volume"].iloc[-20:].mean())
        volume = info.get("volume") or float(hist["Volume"].iloc[-1])
        name = info.get("shortName") or info.get("longName") or ticker

        gap = ((price - prev_close) / prev_close) * 100 if prev_close and prev_close > 0 else None
        rvol = volume / avg_vol if avg_vol and avg_vol > 0 else 0

        close = hist["Close"]
        ret_1d = (close.iloc[-1] / close.iloc[-2] - 1) * 100
        ret_5d = (close.iloc[-1] / close.iloc[-6] - 1) * 100 if len(close) >= 6 else 0

        news = tk.news or []
        headlines = []
        for n in news[:3]:
            content = n.get("content") or n
            title = content.get("title") or n.get("title")
            if title:
                headlines.append(title)

        score = 30
        if rvol >= 3: score += 25
        elif rvol >= 1.5: score += 15
        if gap is not None:
            if gap >= 8: score += 20
            elif gap >= 3: score += 12
            elif gap < 0: score -= 5
        if 0 < ret_1d < 8: score += 10
        if ret_5d > 25: score -= 15
        if headlines: score += 15
        score = max(0, min(100, score))

        reasons = []
        if rvol >= 1.5: reasons.append(f"Relative volume {rvol:.1f}×")
        if gap is not None and gap >= 3: reasons.append(f"Gap {gap:+.1f}%")
        if headlines: reasons.append("Recent news present")
        if 0 < ret_1d < 8: reasons.append(f"Early 1-day momentum +{ret_1d:.1f}%")
        if ret_5d > 25: reasons.append(f"Already extended (+{ret_5d:.1f}% in 5 days)")

        return {
            "ticker": ticker, "name": name, "price": round(price, 3),
            "gap": round(gap, 1) if gap is not None else None,
            "rvol": round(rvol, 1), "ret_1d": round(ret_1d, 1),
            "ret_5d": round(ret_5d, 1), "score": round(score, 1),
            "headlines": headlines, "reasons": reasons
        }
    except:
        return None

with st.sidebar:
    st.header("Controls")
    max_price = st.slider("Max price ($)", 1.0, 10.0, 5.0, 0.5)
    top_n = st.slider("Show top N", 5, 20, 12)
    run = st.button("Run Scan", type="primary")

if run:
    results = []
    progress = st.progress(0)
    status = st.empty()
    for i, t in enumerate(TICKERS):
        status.text(f"Scanning {t}...")
        data = get_data(t)
        if data and data["price"] <= max_price:
            results.append(data)
        progress.progress((i + 1) / len(TICKERS))
    status.text("Done")
    progress.empty()

    if not results:
        st.warning("No stocks matched the filters.")
    else:
        df = pd.DataFrame(results).sort_values("score", ascending=False).head(top_n)
        st.subheader("Ranked Setups")
        st.dataframe(df[["ticker", "price", "gap", "rvol", "ret_1d", "ret_5d", "score"]], use_container_width=True)
        st.divider()
        st.subheader("Details & Reasons")
        for _, row in df.iterrows():
            st.markdown(f"### {row['ticker']} — ${row['price']}  |  Score **{row['score']}/100**")
            st.write(row["name"])
            cols = st.columns(4)
            cols[0].metric("Gap", f"{row['gap']:+.1f}%" if row['gap'] is not None else "n/a")
            cols[1].metric("RVOL", f"{row['rvol']}×")
            cols[2].metric("1-Day", f"{row['ret_1d']:+.1f}%")
            cols[3].metric("5-Day", f"{row['ret_5d']:+.1f}%")
            st.markdown("**Why it showed up:**")
            for r in row["reasons"]:
                st.write(f"→ {r}")
            if row["headlines"]:
                with st.expander("Headlines"):
                    for h in row["headlines"]:
                        st.write(h)
            st.divider()
else:
    st.info("Click **Run Scan** in the sidebar to start.")
