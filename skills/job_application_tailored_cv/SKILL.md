# Job Application by Email with a Tailored CV

Apply to a concrete vacancy by email with an honestly tailored CV, under two human approvals. Works with any email provider and any cloud storage; Outlook and Google Drive appear below only as examples.

## Ler a vaga e decidir a base

- Corre este fluxo apenas para uma vaga concreta que o utilizador trouxer por foto, texto ou link. Não cries candidaturas, follow-ups nem verificações de respostas por iniciativa própria.

- Lê a vaga na íntegra antes de avaliar. Extrai empresa, cargo, regime e localização, requisitos obrigatórios e desejáveis, idioma, prazo, email de candidatura e qualquer pedido extra como pretensão salarial.

- Pede o texto ou o link quando a foto estiver ilegível ou incompleta. Nunca adivinhes requisitos, emails nem destinatários.

- Escolhe o CV base pela trilha da vaga a partir dos CVs originais do utilizador. Usa o CV de Produto para vagas de produto e como base para Project e Delivery Manager. Usa o CV de Agile para Agile Coach e Scrum Master. Cruza evidência real do outro CV apenas quando for relevante.

- Decide o idioma pela evidência da vaga e do mercado alvo. Assinala qualquer divergência entre a impressão do utilizador e a evidência, recomenda o idioma evidenciado e deixa a escolha final para a primeira aprovação.

- Pergunta o email de destino ao utilizador quando a vaga não mostrar email de candidatura. Quando a candidatura for só por plataforma, entrega o PDF aprovado para o utilizador aplicar e regista a candidatura apenas após ele confirmar a submissão.

## Avaliar como recrutador e ATS

- Segue um método de avaliação recrutador+ATS documentado. Verifica primeiro os filtros eliminatórios de elegibilidade, idioma, anos de experiência, certificações obrigatórias e restrições de contrato.

- Para e reporta antes de adaptar quando um filtro eliminatório falhar ou o score ficar abaixo de 50. Avança apenas se o utilizador mandar.

- Pontua com os pesos do método e monta a tabela requisito, evidência e força. Classifica cada lacuna como fatal, ponte ou cosmética e nomeia os riscos que a entrevista vai sondar.

- Grava a avaliação num ficheiro `avaliacao-ats.md` dentro da pasta da vaga, com score antes e depois, o que mudou e os riscos assinalados.

## Adaptar o CV e gerar o PDF

- Adapta apenas com evidência real dos CVs originais ou confirmação do utilizador. Espelha os termos da vaga só com sinónimos verdadeiros. Nunca inventes métricas, ferramentas, títulos nas empresas, datas ou experiência.

- Mantém a ordem de empregadores dos CVs originais nos CVs adaptados. Nunca a invertas por relevância para a vaga.

- Declara níveis de idioma apenas como confirmados pelo utilizador. Mantém os originais e os rascunhos congelados intocados.

- Gera o PDF com um gerador determinístico. Exige uma coluna, headings padrão, datas em MM/AAAA, texto extraível e no máximo 2 páginas. Comprime o texto e regenera quando passar de 2 páginas.

- Corre o teste de extração de texto antes de apresentar o PDF. Confirma nome, contacto, headings, datas, keywords principais da vaga e a ordem de empregadores no texto extraído.

- Nomeia o PDF como `<Nome>-<Cargo>-<Empresa>.pdf` e guarda o MD adaptado, o PDF e a avaliação na pasta da vaga.

## Guardar na cloud (ex.: Google Drive)

- Carrega o PDF aprovado na primeira aprovação para a pasta de CVs personalizados no armazenamento cloud do utilizador (por exemplo Google Drive, OneDrive ou Dropbox). Localiza a pasta por nome em cada execução e confirma o ID antes do upload.

- Verifica o upload listando a pasta após o envio do ficheiro. Reporta o nome do ficheiro e confirma que ele aparece na pasta. Mantém a cópia local na pasta da vaga como registo de trabalho.

- Repete o upload com a versão nova quando o CV mudar após a primeira aprovação. Nunca deixes na cloud uma versão diferente da que foi enviada por email sem assinalar a diferença ao utilizador.

## Aprovações e envio por email

- Apresenta a primeira aprovação com o PDF, o score antes e depois, o que mudou, as lacunas e os riscos. Avança apenas com aprovação explícita do utilizador. Silêncio não é aprovação.

- Pede a pretensão salarial ao utilizador na primeira aprovação quando a vaga a exigir. Nunca inventes um valor.

- Redige o email após a primeira aprovação com assunto contendo o título da vaga e corpo curto de no máximo cerca de 120 palavras. Segue a estrutura aprovada com saudação, uma frase de candidatura, duas a três evidências da tabela requisito e evidência, frase do anexo e assinatura.

- Coloca o LinkedIn e o portfólio apenas na assinatura como URLs completas. Em clientes de email em texto simples, usa URLs completas em vez de texto âncora.

- Mostra o email completo na segunda aprovação com destinatário, assunto, corpo e PDF anexado. Mostra também o texto de qualquer mensagem LinkedIn pedida para essa vaga. Qualquer alteração após a segunda aprovação exige mostrar o texto novo e aprovar outra vez.

- Verifica duplicados na caixa de email antes de enviar, pesquisando o domínio ou o nome da empresa. Para e reporta quando já existir envio para a mesma vaga.

- Envia apenas após a segunda aprovação, para o email indicado na vaga ou o que o utilizador indicar. Para e reporta perante qualquer erro, limite ou aviso do fornecedor de email. Nunca repitas um envio falhado por iniciativa própria.

- Trata a mensagem LinkedIn de interesse como opcional e apenas quando o utilizador a pedir para essa vaga. Verifica o perfil pelo protocolo de links antes de prometer o envio. Para sem enviar quando o LinkedIn exigir créditos InMail, Premium ou pagamento, e reporta exatamente o que ele pede.

## Registar e confirmar

- Regista cada envio num registo de envios com data e hora, empresa, vaga, destinatário, CV usado e idioma.

- Sincroniza o registo com o dashboard de candidaturas após o registo e confirma que a linha entrou. Repete a sincronização e reverifica quando a linha não aparecer.

- Confirma ao utilizador o que saiu com destinatário, assunto, anexo e hora. Diz com clareza que a confirmação de envio prova a saída e não a entrega nem a leitura.

- Atualiza a avaliação da vaga com o desfecho real de cada passo, incluindo bloqueios e cancelamentos decididos pelo utilizador.

## Available connectors

- Any connected email provider (for example Outlook Mail or Gmail) for sending the approved application email with the CV attached and for the pre-send duplicate check.

- Any connected cloud storage (for example Google Drive) for uploading the approved CV PDF to the personalized CVs folder and verifying it by listing.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with a custom connector.

## Websites

- [LinkedIn](https://www.linkedin.com/) for reading a vacancy post or job page the user linked and for verifying a contact profile before any optional interest message. Carry the exact vacancy URL into the browser task and verify the displayed name, role and final address bar URL on the profile.
