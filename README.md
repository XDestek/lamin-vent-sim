# LAMIN • VENT-SIM

Console interativo de simulação de ventilação mecânica em UTI.

🔗 **Acesse online:** https://xdestek.github.io/lamin-vent-sim/

## Funcionalidades

- **Modos ventilatórios:** `VCV`, `PCV` e `PSV`
- **Curvas em tempo real:** Pressão nas vias aéreas (`Paw`), Fluxo e Volume
- **Telemetria respiratória:** `Ppico`, `Pplatô`, `ΔP Driving`, `PEEPtot`, `VTe`, `VMin`, `Cst`, `Rva` e relação `I:E`
- **Controles de parâmetros:** Ajuste direto dos parâmetros ventilatórios na barra inferior
- **Prontuário e cenários:** Painel lateral com dados do paciente (`IBW`, sinais vitais) e cenários clínicos

## Como executar localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/XDestek/lamin-vent-sim.git
   cd lamin-vent-sim
   ```
2. Abra o arquivo `index.html` diretamente no navegador ou sirva com um servidor HTTP local:
   ```bash
   python3 -m http.server 8000
   ```
   Em seguida, acesse `http://localhost:8000`.
