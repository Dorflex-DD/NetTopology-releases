<p align="center">
  <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="NetTopology v3.0.0 — Visual Moderno Escuro" width="100%">
</p>

<h1 align="center">NetTopology</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/NetTopology-releases/releases/latest"><img src="https://img.shields.io/badge/vers%C3%A3o-v3.0.0-0B5CAD" alt="Versão v3.0.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/Formato-Port%C3%A1til%20(.zip)-2EA44F" alt="Portátil ZIP">
  <img src="https://img.shields.io/badge/Visuais-Moderno%20%7C%20W7%20Normal%20%7C%20Cl%C3%A1ssico-1F6FEB" alt="3 Visuais Integrados">
  <img src="https://img.shields.io/badge/Estilo-Cart%C3%B5es%20%2B%20Mermaid-7C3AED" alt="Estilo Mermaid">
  <img src="https://img.shields.io/badge/Idiomas-Portugu%C3%AAs%20%7C%20English-0E7490" alt="Bilíngue PT/EN">
</p>

<p align="center">
  <b>Da coleta CDP/LLDP ao mapa completo da rede em segundos: topologia interativa (Cartões e Estilo Mermaid), análise de resiliência (SPOF) e menor caminho, inventário físico porta a porta e exportação em 10 formatos (PDF, PNG 1x/2x/3x, SVG, Visio .vsdx, Mermaid .mmd, draw.io, Excel .xlsx, CSV, JSON e .topologia) 100% offline.</b><br>
  <sub><i>From raw CDP/LLDP captures to an interactive network topology map in seconds: Standard &amp; Mermaid flowchart styles, resilience (SPOF) &amp; shortest-path analysis, interactive physical port inventory, and 10-format export — 100% offline.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/NetTopology-releases/releases/download/v3.0.0/NetTopology_v3.0.0_executavel_sem-runtime.zip"><b>⬇️ Baixar NetTopology v3.0.0 (GitHub .zip)</b></a> ·
  <a href="https://gitlab.com/fabioffg/NetTopology/-/releases/v3.0.0/downloads/NetTopology_v3.0.0_executavel_sem-runtime.zip"><b>⬇️ Baixar no GitLab (.zip)</b></a> ·
  <a href="#novidades-da-v300">Novidades v3.0.0</a> ·
  <a href="#os-3-visuais-integrados-na-mesma-versão">3 Visuais</a> ·
  <a href="#galeria-de-telas">Galeria</a>
</p>

---

## Novidades da v3.0.0

- **Novo Estilo Mermaid (Fluxograma) integrado ao mapa interativo:** alterne em 1 clique entre **Padrão (Cartões)** e **Mermaid (Fluxograma)** na gaveta lateral, na barra inferior ou pela busca rápida (`Ctrl+K`). Exibe subgrafos pontilhados por camada/localidade, formas diferenciadas por tipo de ativo (roteador em pílula, firewall em hexágono, servidor em cilindro, switch arredondado), exportação direta em **`.mmd` / Markdown** e geração de **PNG/PDF** no estilo escolhido.
- **Inventário Físico completamente reformulado:** navegação direta entre equipamentos (`Anterior / Próximo` e seletor), abas fixas no topo, nova aba **VLANs & Trunks**, tabelas pesquisáveis e filtráveis para **Interfaces** e **Módulos** (com cópia rápida do nº de série), **Port-Channels** agrupados por agregado, painel frontal interativo com pré-visualização ao passar o mouse e legenda SFP/Fibra, e nova exportação em **PDF** além de CSV, JSON e Excel.
- **Enquadramento automático e Diagnóstico aprimorado:** toda a topologia já abre centralizada nos 3 visuais, enlaces críticos sem redundância aparecem de forma legível e clicável na aba Diagnóstico, **Configurações** ganhou rodapé com `Restaurar padrão`, `OK` e `Cancelar` com reversão imediata, e a aba **Interfaces** ganhou filtros por equipamento e tipo de cabo.
- **Distribuição exclusivamente portátil (`.zip`):** basta extrair e executar `NetTopology.exe`, com atualização automática integrada pelo próprio aplicativo.

---

## Estilo Mermaid (Fluxograma) no Mapa Interativo

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/11-mermaid-escuro.png" alt="Estilo Mermaid — Moderno Escuro" width="100%"><br>
      <b>Estilo Mermaid — Moderno Escuro</b>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/12-mermaid-claro.png" alt="Estilo Mermaid — Moderno Claro" width="100%"><br>
      <b>Estilo Mermaid — Moderno Claro</b>
    </td>
  </tr>
</table>

---

## Os 3 Visuais Integrados na Mesma Versão

Um **único pacote portátil (`.zip`)** com os **3 visuais oficiais integrados**, com troca imediata e sem reiniciar em **Configurações › Aparência**:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="NetTopology Moderno Escuro" width="100%"><br>
      <b>Moderno (Escuro)</b><br>
      <sub>Modos Escuro, Claro e Seguir Windows · 5 cores de destaque · Paleta <code>Ctrl+K</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/02-moderno-claro.png" alt="NetTopology Moderno Claro" width="100%"><br>
      <b>Moderno (Claro)</b><br>
      <sub>Alto contraste diurno para apresentações e documentação</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/03-w7-normal.png" alt="NetTopology Windows 7 Normal" width="100%"><br>
      <b>Windows 7 Normal</b><br>
      <sub>Moldura opaca em 10 cores selecionáveis e ícones coloridos</sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/04-w7-classico.png" alt="NetTopology Windows 7 Clássico" width="100%"><br>
      <b>Windows 7 Clássico</b><br>
      <sub>Relevo 3D tradicional, barra em degradê azul-marinho e cantos retos</sub>
    </td>
  </tr>
</table>

---

## Galeria de Telas

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/09-inventario-fisico.png" alt="Inventário Físico Reformulado" width="100%"><br>
      <b>Inventário Físico (Faceplate, Módulos, Interfaces, VLANs &amp; Trunks, Port-Channels e PDF)</b>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/08-funcionalidade-4.png" alt="Diagnóstico e Resiliência" width="100%"><br>
      <b>Diagnóstico de Resiliência (SPOF e enlaces críticos clicáveis)</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/05-funcionalidade-1.png" alt="Central de Exportação — 10 Formatos" width="100%"><br>
      <b>Central de Exportação (10 formatos incluindo Mermaid .mmd)</b>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/10-aparencia-3-visuais.png" alt="Configurações — Aparência" width="100%"><br>
      <b>Configurações › Aparência (3 visuais + OK/Cancelar com reversão)</b>
    </td>
  </tr>
</table>

---

## Download e Como Usar (Portátil `.zip`)

1. Baixe **`NetTopology_v3.0.0_executavel_sem-runtime.zip`** nas [Releases do GitHub](https://github.com/Dorflex-DD/NetTopology-releases/releases/latest) ou nas [Releases do GitLab](https://gitlab.com/fabioffg/NetTopology/-/releases/v3.0.0).
2. Extraia o arquivo `.zip` para qualquer pasta e abra **`NetTopology.exe`**.
3. Arraste suas coletas `.txt` / `.log` (Cisco, Huawei, H3C, HPE Aruba, Juniper, Fortinet, Arista, Dell, Extreme, Palo Alto, MikroTik) para a janela para gerar o mapa e o inventário na hora.
4. **Atualização automática:** versões anteriores podem atualizar diretamente em **Configurações › Atualizações e Retorno › Procurar atualizações agora**.

---

## Licença

© 2024–2026 Fabio Fernando Giacomelli. Uso gratuito conforme [LICENSE](LICENSE).
