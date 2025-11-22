# 🏗 AAOS — Architecture

aaos/
├── core/
│   ├── aaos_engine.py        → main loop
│   ├── system_adapter.py     → system metrics
│   ├── policy_profiles.py    → boost / balanced / eco
│   ├── actions.py            → action planner
│   └── metrics_model.py      → data structure
└── examples/
└── desktop_demo.py

### Core Flow

System Metrics → Optimization Logic → Snapshot → TRINITY (optional)

### API Example
```python
snapshot = engine.tick()
print(snapshot["actions"])

---

## 🧠 4. **AAOS_TRINITY_INTEGRATION.md**  
_(our previous integration doc — paste here as-is)_  
🚀 Already fully ready.

---

## 🌡 5. **Optimization_Algorithms.md**

```markdown
# 🌡 AAOS Optimization Algorithms

| Algorithm | Function |
|-----------|----------|
| Priority Tuner | Boosts foreground app, limits background load |
| Memory Cleaner | Identifies high RAM usage patterns |
| IO Smoother | Spreads heavy disk activity |
| Startup Auditor | Recommends disabling heavy boot tasks |
| Predictive Prefetch (future) | Learns user app flow |

Each algorithm runs in **suggestion-first mode** and may become **self-applying** once approved by TRINITY.

---