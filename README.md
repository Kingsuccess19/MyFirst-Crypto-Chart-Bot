```bash
# /workspace/src/crypto_advisor/__init__.py
__all__ = [
	"advisor",
	"cli",
	"data_provider",
	"rule_engine",
	"sustainability_db",
]
# /workspace/src/crypto_advisor/data_provider.py
import logging
from typing import Dict, List, Optional

import requests


LOGGER = logging.getLogger(__name__)
COINGECKO_BASE_URL = "https://api.coingecko.com/api/v3"

KNOWN_SYMBOL_TO_ID: Dict[str, str] = {
    "BTC": "bitcoin",
    "ETH": "ethereum",
    "SOL": "solana",
    "ADA": "cardano",
    "XRP": "ripple",
    "DOT": "polkadot",
    "MATIC": "matic-network",
    "LTC": "litecoin",
    "BCH": "bitcoin-cash",
    "AVAX": "avalanche-2",
    "DOGE": "dogecoin",
    "TRX": "tron",
    "XMR": "monero",
}

OFFLINE_MARKET_FALLBACK: Dict[str, Dict] = {
    # Minimal stub if API is unreachable.
    "bitcoin": {"id": "bitcoin", "symbol": "btc", "name": "Bitcoin", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "ethereum": {"id": "ethereum", "symbol": "eth", "name": "Ethereum", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "solana": {"id": "solana", "symbol": "sol", "name": "Solana", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "cardano": {"id": "cardano", "symbol": "ada", "name": "Cardano", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "ripple": {"id": "ripple", "symbol": "xrp", "name": "XRP", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "polkadot": {"id": "polkadot", "symbol": "dot", "name": "Polkadot", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "matic-network": {"id": "matic-network", "symbol": "matic", "name": "Polygon", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
    "litecoin": {"id": "litecoin", "symbol": "ltc", "name": "Litecoin", "current_price": None, "price_change_percentage_24h_in_currency": 0.0, "price_change_percentage_7d_in_currency": 0.0, "price_change_percentage_30d_in_currency": 0.0},
}


class CoinGeckoProvider:
    def __init__(self, session: Optional[requests.Session] = None, request_timeout_seconds: float = 15.0) -> None:
        self.session = session or requests.Session()
        self.request_timeout_seconds = request_timeout_seconds
        self.session.headers.update({
            "Accept": "application/json",
            "User-Agent": "crypto-advisor/1.0 (+https://example.local)"
        })

    def _symbols_to_ids(self, symbols_or_ids: List[str]) -> List[str]:
        resolved: List[str] = []
        for token in symbols_or_ids:
            token_upper = token.upper()
            if token_upper in KNOWN_SYMBOL_TO_ID:
                resolved.append(KNOWN_SYMBOL_TO_ID[token_upper])
            else:
                resolved.append(token)
        return list(dict.fromkeys(resolved))

    def get_markets(self, symbols_or_ids: List[str], vs_currency: str = "usd") -> List[Dict]:
        ids = self._symbols_to_ids(symbols_or_ids)
        if not ids:
            return []
        params = {
            "vs_currency": vs_currency,
            "ids": ",".join(ids),
            "order": "market_cap_desc",
            "sparkline": "false",
            "price_change_percentage": "24h,7d,30d",
        }
        url = f"{COINGECKO_BASE_URL}/coins/markets"
        try:
            resp = self.session.get(url, params=params, timeout=self.request_timeout_seconds)
            resp.raise_for_status()
            data = resp.json()
            normalized: List[Dict] = []
            for item in data:
                normalized.append({
                    "id": item.get("id"),
                    "symbol": item.get("symbol"),
                    "name": item.get("name"),
                    "current_price": item.get("current_price"),
                    "price_change_percentage_24h_in_currency": item.get("price_change_percentage_24h_in_currency"),
                    "price_change_percentage_7d_in_currency": item.get("price_change_percentage_7d_in_currency"),
                    "price_change_percentage_30d_in_currency": item.get("price_change_percentage_30d_in_currency"),
                })
            return normalized
        except Exception as exc:  # noqa: BLE001
            LOGGER.warning("CoinGecko request failed: %s", exc)
            result: List[Dict] = []
            for id_ in ids:
                if id_ in OFFLINE_MARKET_FALLBACK:
                    result.append(OFFLINE_MARKET_FALLBACK[id_])
            return result
# /workspace/src/crypto_advisor/sustainability_db.py
from typing import Dict, Optional


SustainabilityRecord = Dict[str, object]

SUSTAINABILITY_DB: Dict[str, SustainabilityRecord] = {
    # Scores are heuristic 0-100. Energy numbers are coarse-order estimates.
    "bitcoin": {
        "symbol": "BTC",
        "consensus": "PoW",
        "energy_kwh_per_tx": 700.0,
        "viability": "High network effects; ossified base layer; scalability via L2.",
        "sustainability_score": 35,
    },
    "ethereum": {
        "symbol": "ETH",
        "consensus": "PoS",
        "energy_kwh_per_tx": 0.03,
        "viability": "Robust dev ecosystem; L2 scaling; fee market.",
        "sustainability_score": 85,
    },
    "solana": {
        "symbol": "SOL",
        "consensus": "PoS",
        "energy_kwh_per_tx": 0.002,
        "viability": "High throughput; improving reliability; strong ecosystem growth.",
        "sustainability_score": 80,
    },
    "cardano": {
        "symbol": "ADA",
        "consensus": "PoS",
        "energy_kwh_per_tx": 0.05,
        "viability": "Academic approach; slower shipping cadence; stable staking.",
        "sustainability_score": 75,
    },
    "ripple": {
        "symbol": "XRP",
        "consensus": "BFT-like",
        "energy_kwh_per_tx": 0.01,
        "viability": "Cross-border payments niche; ongoing regulatory narratives.",
        "sustainability_score": 70,
    },
    "polkadot": {
        "symbol": "DOT",
        "consensus": "NPoS",
        "energy_kwh_per_tx": 0.05,
        "viability": "Parachain model; strong research; evolving product-market fit.",
        "sustainability_score": 72,
    },
    "matic-network": {
        "symbol": "MATIC",
        "consensus": "PoS",
        "energy_kwh_per_tx": 0.01,
        "viability": "Polygon ecosystem; chain mix; moving toward AggLayer vision.",
        "sustainability_score": 78,
    },
    "litecoin": {
        "symbol": "LTC",
        "consensus": "PoW",
        "energy_kwh_per_tx": 20.0,
        "viability": "Payments-focused; conservative changes; smaller dev activity.",
        "sustainability_score": 50,
    },
}

def get_sustainability_record(asset_id_or_symbol: str) -> Optional[SustainabilityRecord]:
    key = asset_id_or_symbol.lower()
    if key in SUSTAINABILITY_DB:
        return SUSTAINABILITY_DB[key]
    for k, v in SUSTAINABILITY_DB.items():
        if v.get("symbol", "").lower() == key:
            return v
    return None
# /workspace/src/crypto_advisor/rule_engine.py
import math
from typing import Dict, Optional, Tuple


def _tanh_normalize(weighted_change: float, scale: float = 25.0) -> float:
    """
    Convert a weighted percent change into a 0..100 score using tanh:
    score = 50 + 50 * tanh(change/scale)
    """
    return max(0.0, min(100.0, 50.0 + 50.0 * math.tanh(weighted_change / scale)))


def compute_profitability_score(market: Dict) -> Tuple[float, str]:
    """
    Use weighted momentum from 24h/7d/30d price change percentages.
    Returns (score, explanation).
    """
    c24 = market.get("price_change_percentage_24h_in_currency") or 0.0
    c7 = market.get("price_change_percentage_7d_in_currency") or 0.0
    c30 = market.get("price_change_percentage_30d_in_currency") or 0.0

    weighted = 0.5 * c24 + 0.3 * c7 + 0.2 * c30
    score = _tanh_normalize(weighted, scale=25.0)
    trend = "uptrend" if weighted > 0 else ("downtrend" if weighted < 0 else "flat")

    explanation = f"Momentum: 24h={c24:.2f}%, 7d={c7:.2f}%, 30d={c30:.2f}% -> {trend}."
    return score, explanation


def compute_sustainability_score(sus: Dict) -> Tuple[float, str]:
    """
    Start with curated sustainability_score (0..100), adjust for energy and consensus.
    Returns (score, explanation).
    """
    base = float(sus.get("sustainability_score", 50))
    energy = float(sus.get("energy_kwh_per_tx", 1.0) or 1.0)
    consensus = str(sus.get("consensus", "Unknown"))

    energy_penalty = min(20.0, 5.0 * math.log10(energy + 1.0))  # 0..~something
    consensus_penalty = 10.0 if consensus.upper() == "POW" else 0.0

    score = max(0.0, min(100.0, base - energy_penalty - consensus_penalty))
    explanation = f"Consensus={consensus}, energy≈{energy} kWh/tx. Base={base:.0f}, penalties={energy_penalty:.1f}+{consensus_penalty:.1f}."

    return score, explanation


def combine_scores(profitability: float, sustainability: float, w_profit: float = 0.6, w_sustain: float = 0.4) -> float:
    return max(0.0, min(100.0, w_profit * profitability + w_sustain * sustainability))


def categorize(score: float) -> str:
    if score >= 80:
        return "Strong Buy"
    if score >= 65:
        return "Buy"
    if score >= 50:
        return "Hold"
    if score >= 35:
        return "Caution"
    return "Avoid"
# /workspace/src/crypto_advisor/advisor.py
from typing import Dict, List

from .rule_engine import compute_profitability_score, compute_sustainability_score, combine_scores, categorize
from .sustainability_db import get_sustainability_record


def analyze_asset(market: Dict) -> Dict:
    sus = get_sustainability_record(market.get("id") or market.get("symbol", ""))
    profitability_score, profit_expl = compute_profitability_score(market)
    if sus:
        sustainability_score, sustain_expl = compute_sustainability_score(sus)
    else:
        sustainability_score, sustain_expl = 50.0, "No sustainability record found; using neutral baseline."

    overall = combine_scores(profitability_score, sustainability_score)
    rating = categorize(overall)

    return {
        "id": market.get("id"),
        "symbol": (market.get("symbol") or "").upper(),
        "name": market.get("name"),
        "current_price": market.get("current_price"),
        "profitability_score": round(profitability_score, 1),
        "sustainability_score": round(sustainability_score, 1),
        "overall_score": round(overall, 1),
        "rating": rating,
        "explanations": {
            "profitability": profit_expl,
            "sustainability": sustain_expl,
        },
    }


def rank_assets(markets: List[Dict]) -> List[Dict]:
    results = [analyze_asset(m) for m in markets]
    return sorted(results, key=lambda r: r["overall_score"], reverse=True)
# /workspace/src/crypto_advisor/cli.py
import argparse
import sys
from typing import List

from tabulate import tabulate

from .data_provider import CoinGeckoProvider, KNOWN_SYMBOL_TO_ID
from .advisor import analyze_asset, rank_assets


BANNER = "Crypto Advisor - Rule-based Chatbot (Designed by Success U. Edoh, Nigeria)"


def _print_analysis(rows: List[dict]) -> None:
    table = []
    for r in rows:
        table.append([
            r.get("symbol"),
            r.get("name"),
            r.get("current_price"),
            r.get("profitability_score"),
            r.get("sustainability_score"),
            r.get("overall_score"),
            r.get("rating"),
        ])
    headers = ["Symbol", "Name", "Price (USD)", "Profitability", "Sustainability", "Overall", "Advice"]
    print(tabulate(table, headers=headers, tablefmt="github", floatfmt=".2f"))


def cmd_analyze(args: argparse.Namespace) -> int:
    provider = CoinGeckoProvider()
    markets = provider.get_markets(args.assets, vs_currency="usd")
    if not markets:
        print("No market data found.", file=sys.stderr)
        return 1
    results = [analyze_asset(m) for m in markets]
    _print_analysis(results)
    print()
    for r in results:
        print(f"{r['symbol']} - {r['rating']} ({r['overall_score']})")
        print(f"  Profitability: {r['explanations']['profitability']}")
        print(f"  Sustainability: {r['explanations']['sustainability']}")
        print()
    return 0


def cmd_compare(args: argparse.Namespace) -> int:
    provider = CoinGeckoProvider()
    markets = provider.get_markets(args.assets, vs_currency="usd")
    if not markets:
        print("No market data found.", file=sys.stderr)
        return 1
    ranked = rank_assets(markets)
    _print_analysis(ranked)
    return 0


def cmd_top(args: argparse.Namespace) -> int:
    provider = CoinGeckoProvider()
    shortlist = list(KNOWN_SYMBOL_TO_ID.keys())
    markets = provider.get_markets(shortlist, vs_currency="usd")
    ranked = rank_assets(markets)
    topn = ranked[: args.n]
    _print_analysis(topn)
    return 0


def cmd_chat(args: argparse.Namespace) -> int:
    print(BANNER)
    print("Type commands like: analyze BTC, compare BTC ETH SOL, top 3, or quit")
    provider = CoinGeckoProvider()
    while True:
        try:
            line = input("> ").strip()
        except (EOFError, KeyboardInterrupt):
            print()
            break
        if not line:
            continue
        if line.lower() in {"quit", "exit"}:
            break
        tokens = line.split()
        if tokens[0].lower() == "analyze":
            assets = tokens[1:] or []
            if not assets:
                print("Usage: analyze SYMBOL [SYMBOL...]")
                continue
            markets = provider.get_markets(assets, vs_currency="usd")
            if not markets:
                print("No market data found.")
                continue
            results = [analyze_asset(m) for m in markets]
            _print_analysis(results)
            continue
        if tokens[0].lower() == "compare":
            assets = tokens[1:] or []
            if len(assets) < 2:
                print("Usage: compare SYMBOL SYMBOL [SYMBOL...] (min 2)")
                continue
            markets = provider.get_markets(assets, vs_currency="usd")
            if not markets:
                print("No market data found.")
                continue
            ranked = rank_assets(markets)
            _print_analysis(ranked)
            continue
        if tokens[0].lower() == "top":
            try:
                n = int(tokens[1]) if len(tokens) > 1 else 5
            except ValueError:
                print("Usage: top N")
                continue
            shortlist = list(KNOWN_SYMBOL_TO_ID.keys())
            markets = provider.get_markets(shortlist, vs_currency="usd")
            ranked = rank_assets(markets)
            _print_analysis(ranked[:n])
            continue
        print("Unknown command. Try: analyze, compare, top, quit")
    return 0


def build_parser() -> argparse.ArgumentParser:
    p = argparse.ArgumentParser(prog="crypto-advisor", description=BANNER)
    sub = p.add_subparsers(dest="cmd", required=True)

    a = sub.add_parser("analyze", help="Analyze one or more assets")
    a.add_argument("assets", nargs="+", help="Asset symbols or CoinGecko ids (e.g., BTC ETH solana)")
    a.set_defaults(func=cmd_analyze)

    c = sub.add_parser("compare", help="Compare multiple assets and rank")
    c.add_argument("assets", nargs="+", help="Asset symbols or CoinGecko ids (min 2)")
    c.set_defaults(func=cmd_compare)

    t = sub.add_parser("top", help="Show top-N by overall score from a preset shortlist")
    t.add_argument("-n", type=int, default=5, help="Number of assets to display")
    t.set_defaults(func=cmd_top)

    sub.add_parser("chat", help="Interactive chatbot mode").set_defaults(func=cmd_chat)

    return p


def main(argv: List[str] = None) -> int:
    parser = build_parser()
    args = parser.parse_args(argv)
    return args.func(args)


if __name__ == "__main__":
    raise SystemExit(main())
