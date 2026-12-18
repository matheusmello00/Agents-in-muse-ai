<div align="center">

[English](README.md) · **🌐 Português** · [Español](README.es.md)

<img src="assets/banner.svg" alt="Agentes no Muse AI — Matheus Mello" width="100%">

*Skills de agente que projetei e rodo em produção com o Muse: playbooks reutilizáveis que transformam fluxos recorrentes e propensos a erro em automações com gates e auditáveis — o agente prepara tudo, e eu mantenho o controle de cada passo consequente.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Fale%20comigo-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Conversar-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/Agents-in-muse-ai?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Comece pela automação de que você precisa

Estas skills alimentam automações reais no meu dia a dia: construção de rede profissional no LinkedIn, candidaturas a vagas com CVs adaptados e monitoramento de preços para compras. Elas nasceram de falhas reais — links de perfil inválidos, uma mensagem enviada com texto inventado, uma "oferta" que não era comprável — e cada uma codifica a correção como regra permanente.

| Skill | O que faz | App |
| --- | --- | --- |
| [`gated_network_outreach`](skills/gated_network_outreach/SKILL.md) | Outreach recorrente em rede profissional com links verificados, prévia antes do envio e autorizações permanentes de lote | LinkedIn |
| [`linkedin_network_growth`](skills/linkedin_network_growth/SKILL.md) | Cresça sua rede no LinkedIn: varreduras de aceitações com classificação baseada em evidências, prévia obrigatória, revalidação no envio | LinkedIn |
| [`job_application_tailored_cv`](skills/job_application_tailored_cv/SKILL.md) | Candidaturas por e-mail: avaliação recrutador+ATS, adaptação honesta do CV, dois gates de aprovação antes do envio | E-mail |
| [`price_stock_buyability_gate`](skills/price_stock_buyability_gate/SKILL.md) | Gate de verificação de preço/estoque: comprável, escopo de estoque, variante exata e total real antes de chamar algo de oferta | Muse |

Cada pasta de skill contém um `SKILL.md` (o playbook que o agente segue) e um `skill.yaml` (metadados: nome, título, descrição, categoria).

## 🧱 Princípios de design

Toda skill deste repositório segue os mesmos princípios:

1. **Gates humanos em ações consequentes.** Nada é enviado, candidatado ou comprado sem minha aprovação registrada do conteúdo exato.
2. **Um registro é a máquina de estados.** Cada pessoa, candidatura ou produto tem um estado explícito, movido apenas quando a ação definidora realmente aconteceu, com evidência e timestamp.
3. **Verificar, depois persistir.** Um fato checado mas não salvo conta como não verificado. URLs finais, preços e classificações são guardados com sua fonte e horário de verificação.
4. **Execução literal.** Templates aprovados são enviados caractere por caractere, apenas com as substituições que o script nomeia. Casos ambíguos são sinalizados, nunca decididos silenciosamente.
5. **Parar limpo.** Limites de plataforma, avisos ou bloqueios de login param a execução imediatamente e produzem um relatório parcial exato — nunca um contorno.
6. **Enviar uma vez, confirmar visivelmente.** Resultados incertos são reconciliados contra a conversa/registro antes de qualquer reenvio, para que ninguém receba duplicado.

## 🛠️ As skills em detalhe

### 1. Gated Network Outreach

Roda varreduras recorrentes de outreach em redes profissionais (LinkedIn) sem nunca enviar a mensagem errada para a pessoa errada.

**Fluxo**

1. **Verificar e salvar cada link** — abrir o perfil, confirmar nome/cargo exibidos, copiar a URL final da barra de endereços após redirecionamentos, reabri-la para confirmar a mesma pessoa e salvá-la com fonte e timestamp. Hrefs de resultados de busca não abertos e slugs adivinhados nunca são usados.
2. **Registro como máquina de estados** — uma linha por pessoa (`candidate → verified → awaiting approval → approved → sent / blocked`). Ausência de marcador de enviado nunca significa "enviável".
3. **Prévia antes do envio** — varreduras agendadas verificam, compõem as mensagens exatas a partir do script aprovado e reportam exemplos para aprovação. Lotes de convites podem rodar sob uma *autorização permanente registrada* nomeando critérios, tamanho do lote e política de nota.
4. **Enviar exatamente uma vez** — comparar contra o script caractere por caractere, contar pendentes antes/depois, parar imediatamente em qualquer limite da plataforma e reportar enviados / aguardando / bloqueados separadamente.

```mermaid
flowchart TD
    A[Encontrar candidato] --> B[Abrir perfil e verificar nome + cargo]
    B --> C[Copiar URL final, reabrir para confirmar]
    C --> D[Salvar no registro com evidência]
    D --> E{A autorização permanente de lote cobre esta pessoa?}
    E -->|Sim, lote de convites| F[Enviar convite durante a visita de verificação]
    E -->|Não, envio de mensagem| G[Compor mensagem literal, adicionar à lista de aguardando aprovação]
    G --> H[Prévia com exemplos]
    H --> I{Aprovação registrada?}
    I -->|Sim| J[Revalidar e enviar uma vez]
    I -->|Não| K[Deixar intacto para a próxima execução]
    F --> L[Atualizar registro + reportar contagens]
    J --> L
```

### 2. LinkedIn Network Growth — Aceitações e Agradecimentos

Cresça sua rede no LinkedIn de forma controlada, para qualquer mercado ou região-alvo: detecte quem aceitou um convite, classifique a partir do perfil aberto e envie a mensagem de agradecimento aprovada — somente após uma prévia obrigatória. Você define o público (recrutadores, pares da sua área, consultorias, pessoas na sua cidade-alvo); a skill impõe os gates.

**Fluxo**

1. **Verificar aceitações** — confirmar conexões de 1º grau contra o registro; abrir cada novo perfil e salvar URL final, headline, cargo, empresa e horário de verificação. Pessoas fora do registro são sinalizadas, nunca recebem mensagem automaticamente.
2. **Classificar apenas a partir do perfil aberto** — Recrutador (cargo claro de recrutamento), Par (produto/agilidade/delivery) ou Ambíguo (gestão de consultoria, RH pouco claro, nomes compostos). Sem perfil aberto, não há classificação nem idioma atribuído.
3. **Prévia obrigatória** — compor cada mensagem caractere por caractere a partir do script aprovado (apenas a substituição do primeiro nome), mostrar exemplos, a lista completa de destinatários com evidência de classificação e sinalizar casos ambíguos.
4. **Enviar com revalidação** — após aprovação registrada, reabrir cada perfil e reconferir a classificação contra o headline exibido; divergências são retidas, não enviadas. Compor com quebras de linha via Shift+Enter, comparar contra o template, enviar uma vez, confirmar visivelmente.
5. **Registrar, sincronizar, reportar** — atualizar estados, sincronizar o dashboard e reportar exatamente o que foi enviado, retido ou deixado aguardando aprovação. Mensalmente: retirar convites pendentes há mais de 4 semanas.

```mermaid
flowchart TD
    A[Varredura: checar convites] --> B{Aceito e no registro?}
    B -->|Não| C[Sinalizar para decisão do usuário, não enviar nada]
    B -->|Sim| D[Abrir perfil, salvar evidência]
    D --> E{Perfil aberto?}
    E -->|Não| F[Ambíguo em espera, sem idioma]
    E -->|Sim| G[Classificar: Recrutador / Par / Ambíguo]
    G --> H[Compor mensagem literal a partir do script]
    H --> I[Prévia: exemplos + evidências + sinalizações]
    I --> J{Aprovação registrada?}
    J -->|Não| K[Lista de aguardando aprovação segue para a próxima execução]
    J -->|Sim| L[Reabrir perfil, revalidar classificação]
    L --> M{A classificação ainda confere?}
    M -->|Não| N[Reter pessoa, reportar divergência]
    M -->|Sim| O[Enviar uma vez, confirmar na conversa]
    O --> P[Atualizar registro, sincronizar dashboard, reportar]
```

### 3. Candidatura por E-mail com CV Adaptado

Candidaturas por e-mail com fluxo de aprovação em dois gates: o agente avalia e adapta, eu aprovo o CV, depois aprovo o e-mail exato, e só então algo é enviado.

**Fluxo**

1. **Ler a vaga** — extrair empresa, cargo, requisitos, idioma, prazo e o e-mail de candidatura. Nunca adivinhar requisitos ou destinatários; se nenhum e-mail for exibido, perguntar.
2. **Avaliar como recrutador + ATS** — filtros eliminatórios primeiro (elegibilidade, idioma, experiência, certificações obrigatórias), depois uma pontuação de 100 pontos com tabela requisito→evidência e lacunas classificadas como fatais / contornáveis / cosméticas. Abaixo de 50 ou um eliminatório reprovado para o fluxo.
3. **Adaptar honestamente** — adaptar o CV base correto usando apenas evidências reais; espelhar termos da vaga com sinônimos verdadeiros; nunca inventar métricas, ferramentas ou datas. Gerar um PDF seguro para ATS (coluna única, títulos padrão, ≤2 páginas) e rodar um teste de extração de texto.
4. **Gate 1 — aprovação do CV** — apresentar o PDF com pontuações antes/depois, mudanças, lacunas e riscos. O PDF aprovado é enviado para o seu armazenamento em nuvem (ex.: Google Drive) e verificado por listagem.
5. **Gate 2 — aprovação do e-mail** — redigir um e-mail curto (~120 palavras) com o título da vaga no assunto, 2–3 pontos de evidência e links de assinatura como URLs completas. Mostrar o e-mail completo; qualquer mudança após aprovação exige reaprovação.
6. **Enviar e registrar** — checagem de duplicidade primeiro, enviar pelo seu provedor de e-mail somente após o Gate 2, registrar o envio, sincronizar o dashboard de candidaturas e confirmar honestamente (confirmação de envio prova o despacho, não a entrega).

```mermaid
flowchart TD
    A[Vaga: foto, texto ou link] --> B[Ler na íntegra, extrair requisitos + e-mail]
    B --> C[Avaliação recrutador + ATS]
    C --> D{Eliminatório reprovado ou pontuação < 50?}
    D -->|Sim| E[Parar e reportar]
    D -->|Não| F[Adaptar CV apenas com evidências reais]
    F --> G[Gerar PDF + teste de extração ATS]
    G --> H[Gate 1: usuário aprova o CV]
    H --> I[Enviar PDF aprovado para a nuvem, verificar]
    I --> J[Redigir e-mail ~120 palavras]
    J --> K[Gate 2: usuário aprova o e-mail exato]
    K --> L[Checagem de duplicidade, depois enviar por e-mail]
    L --> M[Registrar envio + sincronizar dashboard + confirmar]
```

### 4. Gate de Comprável — Preço e Estoque

Um gate de verificação para pesquisa de compras e monitoramento de preços: um preço anunciado ou um rótulo "em estoque" é um lead, não uma oferta, até que cada checagem passe na mesma passagem.

**Fluxo**

1. **Verificar se é comprável** — confirmar um caminho de compra ativo (adicionar ao carrinho, comprar online, reservar, rota nomeada em loja física). Um botão "avise-me" significa *não comprável online*.
2. **Declarar o escopo de estoque exatamente** — online, entrega e cada loja física nomeada são reportados separadamente; estoque em uma loja nunca é generalizado.
3. **Confirmar a variante exata** — modelo, condição, conteúdo da caixa e requisitos de mercado (SO incluso, layout de teclado, compatibilidade) contra cada requisito decisivo.
4. **Calcular o total real** — preço mais qualquer item obrigatório fora da caixa (carregador, adaptador) e frete/taxas; comparar contra o orçamento mostrando preço de vitrine e total real.
5. **Apresentar verificado vs. não confirmado separadamente** — linguagem de "oferta verificada" apenas quando comprável, escopo de estoque, preço, variante e total real foram todos confirmados juntos, com o timestamp da checagem. Qualquer coisa faltando um item do gate é rotulada como lead com o próximo passo concreto. Correções posteriores são enviadas prontamente, nomeando a afirmação anterior.

```mermaid
flowchart TD
    A[Lead de preço ou estoque] --> B{Caminho de compra ativo?}
    B -->|Não| C[Apenas lead: não comprável online]
    B -->|Sim| D[Declarar escopo exato de estoque]
    D --> E{Variante exata + requisitos de mercado confirmados?}
    E -->|Não| F[Não confirmado: nomear a checagem faltante]
    E -->|Sim| G[Calcular total real incl. itens faltantes]
    G --> H{Total real dentro do orçamento?}
    H -->|Não| I[Reportar total real, não é oferta]
    H -->|Sim| J[Oferta verificada: preço, escopo, total, horário da checagem]
```

## 🔌 Funciona com

[Muse](https://muse.ai), o agente pessoal de IA da Meta. Cada skill roda com as conexões que seu fluxo precisa — por exemplo, seu provedor de e-mail para candidaturas, ou sua sessão do LinkedIn logada no navegador do Muse para crescimento de rede. As skills são playbooks em Markdown puro: nenhuma chave de API ou serviço externo é necessário para lê-las.

## 📦 Use estas skills no seu próprio Muse

Cada skill é uma pasta autossuficiente (`SKILL.md` + `skill.yaml`). Instalar uma leva alguns minutos:

1. **Clone este repositório**
   ```bash
   git clone https://github.com/matheusmello00/Agents-in-muse-ai.git
   ```
2. **Adicione a pasta da skill ao seu Muse.** Copie a pasta para o seu diretório de skills personalizadas do Muse (`~/workspace/custom-skills/<skill-name>/`), ou simplesmente envie ao seu Muse o link para o `SKILL.md` da skill e peça: *"Salve isto como uma skill personalizada para mim."* O Muse a guardará e carregará sempre que uma tarefa correspondente começar.
3. **Crie seus próprios arquivos de trabalho.** As skills referenciam um registro (uma linha por pessoa/candidatura/produto, com estados explícitos) e, onde relevante, um script de mensagem aprovado. Peça ao seu Muse para criar ambos a partir da descrição da skill, com seu público, seus templates e suas regras de aprovação.
4. **Conecte o que a skill precisa** — por exemplo, seu provedor de e-mail para candidaturas, ou sua sessão do LinkedIn logada no navegador do Muse para crescimento de rede.
5. **Rode com os gates ligados.** Comece com um lote piloto pequeno, revise a prévia, aprove explicitamente e só então deixe enviar. Execuções agendadas (varreduras diárias, lotes semanais, monitoramento de preços) referenciam a mesma skill, então cada execução segue os mesmos gates e o registro carrega o estado entre execuções.

Os padrões — verificação de links, prévia antes do envio, aprovações em dois gates, checagens de comprável — se transferem para qualquer automação de agente que toque outras pessoas ou dinheiro. Adapte público, templates e limiares ao seu contexto; mantenha os gates.

## 👤 Autor

Feito por [Matheus Mello](https://github.com/matheusmello00) — Senior Product Manager & Agile Coach, 19+ anos em produto, transformação ágil e delivery de TI (pagamentos, adoção de IA, governança ágil em larga escala).

- LinkedIn: [linkedin.com/in/matheusmello00](https://www.linkedin.com/in/matheusmello00)
- Portfólio: [matheusmello.lovable.app](https://matheusmello.lovable.app)
- GitHub: [@matheusmello00](https://github.com/matheusmello00)
