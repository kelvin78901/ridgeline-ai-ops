# Ridgeline AI Ops — Streamlit Dashboard Skill

## When to use
When building or modifying any Streamlit page in this project.

## Design system

### Colors
- Background: #0f172a (dark navy)
- Card background: #1e293b
- Accent: #38bdf8 (sky blue)
- Success: #34d399 (green)
- Warning: #fbbf24 (amber)
- Danger: #f87171 (red)
- Text primary: #f8fafc
- Text secondary: #94a3b8

### Layout rules
- Always use `st.set_page_config(page_title="...", layout="wide", page_icon="🏔️")`
- Apply dark theme CSS via `st.markdown()` with `unsafe_allow_html=True`
- KPI cards at the top of every page (use `st.columns` with `st.metric`)
- One main visualization in the middle
- Detail table at the bottom

### Dark theme CSS snippet
```python
st.markdown("""
<style>
    .stApp { background-color: #0f172a; }
    .stMetric { background: #1e293b; padding: 16px; border-radius: 8px; }
    .stMetric label { color: #94a3b8 !important; }
    .stMetric [data-testid="stMetricValue"] { color: #f8fafc !important; }
    h1, h2, h3 { color: #f8fafc !important; }
    .stDataFrame { background: #1e293b; }
</style>
""", unsafe_allow_html=True)
```

### Caching pattern
```python
import json, os

CACHE_PATH = "results/module_name.json"

def load_or_compute():
    if os.path.exists(CACHE_PATH):
        with open(CACHE_PATH) as f:
            return json.load(f)
    # Compute results (expensive API calls)
    results = expensive_computation()
    os.makedirs("results", exist_ok=True)
    with open(CACHE_PATH, "w") as f:
        json.dump(results, f, indent=2)
    return results
```

## Common mistakes to avoid
- Don't make Claude API calls on every page load — always cache
- Don't use `st.spinner` for cached data — it's instant
- Don't forget `os.makedirs("results", exist_ok=True)` before writing
- Don't use default Streamlit light theme — apply dark CSS
