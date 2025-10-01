
# Multi-Drug Resistance Network Mapper

This program maps the relationships between **antimicrobial drugs** and their associated **resistance genes** using Python.  
It is especially relevant in microbiology and infectious disease research (e.g., multi-drug resistant tuberculosis).

---

##  Project Overview
- Build a **network graph** where:
  - Drug nodes are connected to resistance gene nodes.
  - Shared genes create connections across multiple drugs.
- Identify key genes responsible for resistance to multiple drugs.
- it is Visualized using the network using **NetworkX** and **Matplotlib/Plotly**.

---

## 🛠️ Tools & Libraries
- **pandas** → Handle dataset (CSV).
- **networkx** → Build & analyze resistance networks.
- **matplotlib** → Static visualizations.
- **plotly** → (Optional) Interactive network visualization.

---

## 📂 Dataset
File: `drug_resistance_network.csv`  

| Drug        | Resistance_Gene |
|-------------|-----------------|
| Rifampicin  | rpoB            |
| Isoniazid   | katG            |
| Isoniazid   | inhA            |
| Ethambutol  | embB            |
| Streptomycin| rrs             |
| Streptomycin| rpsL            |
| Rifampicin  | rpoC            |
| Kanamycin   | rrs             |
| Amikacin    | rrs             |
| Capreomycin | rrs             |
| Ofloxacin   | gyrA            |
| Levofloxacin| gyrB            |

---

---

## 📊 Expected Output
- **Network graph** with drugs and resistance genes as nodes.
- Highlight of key resistance genes involved in multi-drug resistance.
- Optionally, an **interactive Plotly visualization**.

# Network Graph

![Network Graph](img\network_mapper.png)


---

## Key Resistance Genes
```
python
# Find genes causing resistance to multiple drugs
degree_centrality = nx.degree_centrality(G)
important_genes = {node: degree for node, degree in degree_centrality.items() if "Gene" in node or node.islower()}

print("Key Resistance Genes:", important_genes)
```
Key Resistance Genes: {'rrs': 0.23529411764705882}
---

## Interactive Visualization (Optional)
![Interactive Visualization](img\interactive_plot.png)


---
## code
```
import plotly.graph_objects as go

pos = nx.spring_layout(G)
edge_x = []
edge_y = []
for edge in G.edges():
    x0, y0 = pos[edge[0]]
    x1, y1 = pos[edge[1]]
    edge_x.extend([x0, x1, None])
    edge_y.extend([y0, y1, None])
    
# Create lists for node positions and labels (do this only once)
node_x = [pos[node][0] for node in G.nodes()]
node_y = [pos[node][1] for node in G.nodes()]
text = list(G.nodes())
edge_trace = go.Scatter(x=edge_x, y=edge_y,
                        line=dict(width=1, color='#888'),
                        hoverinfo='none',
                        mode='lines')


node_trace = go.Scatter(
    x=node_x, y=node_y,
    mode='markers+text',
    text=text,
    textposition="top center",
    hoverinfo='text',
    marker=dict(size=22, color='lightblue', line_width=2))

fig = go.Figure(data=[edge_trace, node_trace],
             layout=go.Layout(
                showlegend=False,
                hovermode='closest',
                margin=dict(b=0,l=0,r=0,t=0)
            ))
fig.show()
```

---

## project Showing relation between resistance and genes

---
