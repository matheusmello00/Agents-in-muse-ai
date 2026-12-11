# LinkedIn Network Growth — Acceptances and Thank-Yous

Grow a professional network on LinkedIn in a controlled way: check who accepted your connection invitations and send the approved welcome/thank-you message. People research, company follows and sending new invitations are a separate automation with their own scope; never mix the two. Works for any target market or region — define your audience (for example recruiters, peers in your field, consultancies in your target city) in the register, not in this skill.

## Âmbito e fronteiras

- Trata apenas de aceitações confirmadas e do agradecimento pós-conexão. Um atraso de um dia ou mais entre a aceitação e o agradecimento é aceitável.
- Nunca verificar nem reportar respostas às mensagens: é o utilizador que verifica e continua as conversas. Nunca abrir a caixa de mensagens para procurar respostas nem responder a ninguém nesta automação.
- Nunca enviar convites novos, follows nem candidaturas aqui.
- Entrega relatórios apenas no chat dedicado a esta automação e apenas quando houver novidades ou bloqueios que precisem do utilizador.

## Fontes de verdade

- Modelos literais e regras de estilo: um ficheiro de script aprovado. Lê este ficheiro no início de cada execução; os textos vivem lá, não nesta skill.
- Registo de estados partilhado: um ficheiro de registo com uma linha por pessoa e um estado explícito: `convidado`, `aceite`, `agradecido`, `retirado`. Só mover de estado quando a ação que define o estado aconteceu, com data e evidência.
- Dashboard: sincronizado a partir do registo depois de cada atualização, mesmo sem novidades para o chat.

## Verificar aceitações

- Confirma no LinkedIn, na sessão iniciada do utilizador, quais convites `convidado` passaram a conexão de 1.º grau (lista de conexões / My Network / diálogo de convites aceitos). Nunca assumas aceitação sem confirmação.
- Abre o perfil de cada aceitação nova e guarda no registo: URL final após redirecionamentos, nome exibido, headline, cargo atual, empresa, data de conexão e hora da verificação. URL verificado mas não guardado conta como não verificado. Nunca uses hrefs de resultados de pesquisa não abertos nem slugs adivinhados.
- Pessoas fora do registo que apareçam como novas conexões nunca recebem agradecimento automático: assinala-as para decisão do utilizador.
- Conexões pré-automação já agradecidas em teste ficam excluídas, mesmo que mostrem datas de conexão recentes.
- Se o LinkedIn pedir login ou uma ação só do utilizador, para sem enviar nada, regista o bloqueio e reporta-o sem inventar resultados.

## Classificar o destinatário (só a partir do perfil aberto)

- Classifica apenas com o perfil aberto e a evidência guardada. Headline inferido de listas, grupo do registo ou fonte da vaga nunca classificam ninguém.
- Se o perfil não puder ser aberto (limite de pesquisas de perfis ou bloqueio), a pessoa fica **ambígua em espera**, sem classificação e sem idioma atribuído, nunca par por defeito.
- **Recrutador**: cargo claramente de recrutamento no headline ou na função atual: Talent Acquisition, Recruiter, Recruitment, TA em qualquer nível, Staffing, People & Talent, Talent Partner, People/HR Partner com contratação, HR Tech com foco em aquisição. Usa as variantes R1/R2 do idioma do perfil, alternadas entre si: apresentação breve do utilizador, link para o portfólio (se tiver um) e disponibilidade para oportunidades.
- **Par**: produto, agilidade, delivery, engenharia e afins. Usa as variantes 1/2 do idioma do perfil, alternadas: troca colaborativa entre pares.
- **Ambíguo por defeito**: gestão em consultorias (Manager, Business Manager, Delivery Manager com equipa), HR de estratégia/organização sem contratação clara, HR generalista sem sinal de recrutamento, nome próprio composto duvidoso, identidade apenas provável. Não classifiques sozinho; assinala na prévia para o utilizador decidir.
- Idioma apenas do perfil aberto: usa o idioma em que o perfil está escrito (por exemplo ES, EN ou PT); se o perfil misturar idiomas, usa o do headline. Sem perfil aberto, sem idioma.
- Regista a classificação de cada pessoa com a evidência (headline, cargo, base, hora) e mostra essa evidência na prévia.

## Compor e mostrar a prévia (obrigatório antes de enviar)

- Nunca envies agradecimentos diretamente a aceitações novas. A prévia é permanente: verifica, compõe, regista como `aceite, a aguardar aprovação` e reporta com um ou dois exemplos compostos exatamente como sairiam, a lista completa de destinatários com classificação, headline, cargo, idioma e variante, e casos ambíguos assinalados.
- Compõe cada mensagem como cópia carácter a carácter do modelo do script, incluindo a quebra de linha entre cada frase. A única substituição permitida é o primeiro nome. Nunca cites a empresa da pessoa, nunca uses travessões, nunca menciones dados pessoais do utilizador (por exemplo, planos de mudança), nunca inventes ou adaptes palavras.
- Caso não coberto pelo script, perfil não aberto ou identidade não confirmada: não envies; reporta e espera pela decisão.
- O envio só acontece depois de a aprovação estar registada no registo, com as pessoas e a versão dos modelos que cobre. Sem aprovação registada, ninguém recebe nada e o relatório diz apenas quem continua a aguardar. Uma lista em espera explícita atravessa execuções: execuções seguintes leem-na primeiro e não tocam em quem lá está.

## Enviar após aprovação (com revalidação)

- Para cada pessoa aprovada: reabre o perfil e reconfirma nome exibido, 1.º grau e **classificação contra o headline/cargo exibido**. Se a classificação divergir da aprovada, essa pessoa fica retida, não recebe nada, e a divergência é reportada para nova aprovação.
- Abre a conversa e confirma que ainda não há agradecimento do utilizador. Compõe o texto literal com as quebras de linha usando Shift+Enter (Enter simples envia a mensagem e nunca é usado a meio do texto); relê o compositor e compara carácter a carácter com o modelo, incluindo quebras de linha; só então envia, uma única vez, e confirma a mensagem visível na conversa.
- Ritmo humano, com pausas breves entre mensagens. Uma mensagem automática por pessoa, nunca uma sequência.
- Se um envio parecer preso em "a enviar", verifica a conversa e a caixa de mensagens antes de qualquer reenvio, para ninguém receber duplicado. Resultado desconhecido nunca se resolve com reenvio cego.
- Se o LinkedIn mostrar limite, aviso ou restrição em qualquer momento: para de imediato, não tentes contornar, regista o que já foi feito e reporta o aviso exato com o lote parcial.
- Quando um modelo ou tamanho de lote muda, envia primeiro um piloto pequeno aprovado e confirma que aterrou bem antes do resto.
- Erro de classificação detetado depois do envio: nunca envies segunda mensagem por iniciativa própria. Reporta, propõe a correção (mensagem de apresentação como seguimento, texto para aprovação) e só envia após aprovação registada.

## Registar, sincronizar e reportar

- Atualiza o registo por pessoa: `agradecido` com data, classificação, evidência e variante/idioma; falhas e retidos ficam `aceite` com o motivo para a varredura seguinte; aceitações novas sem aprovação ficam a aguardar aprovação.
- Mantém as contagens no registo: convites pendentes, aceites, agradecidos e taxa de aceitação provisória, distinguindo os convites da automação de pendentes pré-existentes e excluindo as conexões de teste pré-automação da taxa.
- Sincroniza o dashboard após atualizar o registo; se falhar, regista a falha (uma sincronização diária de segurança cobre a diferença).
- O relatório diz exatamente o que foi enviado, a quem, o que aguarda aprovação, quem ficou retido e porquê, e as contagens atualizadas. Sem novidades, termina sem relatório ao chat.

## Manutenção da rede

- Na primeira execução de cada mês: retira convites pendentes há mais de 4 semanas, regista `retirado` com a data e reporta quantos foram retirados.
- Se a taxa de aceitação acumulada ficar abaixo de 20% depois de 40 convites enviados, reporta e recomenda rever mira e textos antes de novos convites; pausar a rotina semanal é decisão do utilizador.
- Checkpoints datados (ex.: avaliação formal da taxa) calculam a taxa dos lotes maduros, reportam lotes imaturos à parte e propõem ajustes sem os aplicar.

## Websites

- [LinkedIn](https://www.linkedin.com/) para perfis, conexões e mensagens. Leva para a tarefa do browser a linha exata do registo, o URL final verificado do perfil e o texto literal aprovado; confirma nome, cargo e 1.º grau no perfil aberto antes de qualquer envio. Nunca peças nem transportes palavras-passe no texto da tarefa.
