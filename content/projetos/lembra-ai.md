---
title: Lembra Aí
aliases: [Lembra Aí, lembra-ai]
tags: [projeto, android, app-voz]
status: versão 2 em teste
criado: 2026-12-20
atualizado: 2026-12-23
---

# Lembra Aí

Secretária de voz para Android. A pessoa não digita: aperta o microfone, fala o que quer lembrar, a assistente (padrão "Clara") entende, confirma com o dia da semana, guarda na gaveta certa e avisa na hora certa: primeiro fala, e se ninguém responder vira alarme.

- **Pasta:** `D:\projetos\lembra-ai`
- **Pacote:** `br.com.jacquessiman.lembraai`
- **Desenvolvedor:** Jacques Estevan Siman
- **Público:** qualquer pessoa, com atenção especial a quem é mais velho

Notas ligadas: [[Lembra Aí - Interpretador de fala]] · [[Lembra Aí - Avisos]] · [[Lembra Aí - Pendências]]

## Stack

- Kotlin, Jetpack Compose, Material 3, MVVM, um módulo `app`
- minSdk 26, targetSdk 36, Java 17, Gradle 8.13, AGP 8.13.0
- Room para o banco e SharedPreferences para as configurações
- SpeechRecognizer (pt-BR) para ouvir e TextToSpeech para falar
- AlarmManager para os alarmes exatos
- Sem servidor e sem chave de API. Internet só para o clima (Open-Meteo); nenhum lembrete sai do celular
- Widget clássico (RemoteViews), sem Glance

## Estrutura de pastas

```
app/src/main/java/br/com/jacquessiman/lembraai/
├── domain/   modelos, categorias, antecedências, conta de datas, etapas do aviso, falas da assistente, perfil, clima, cores do dia
├── parser/   interpretador de fala, respostas ao aviso ("feito", "daqui a 10 minutos"), respostas do cadastro, ParserIA (desativada)
├── data/     banco Room, preferências e perfil, repositório, diário de eventos, clima
├── alarm/    agendador, aviso em etapas (Avisador), receivers, notificações, serviço de voz, tela de alarme, rotinas (resumo, saída, parabéns), widget
├── voice/    conversa, microfone, fala
└── ui/       ViewModel, componentes, telas
app/src/test/   testes do interpretador, da agenda e da conversa
```

`domain`, `parser` e `voice/Conversa.kt` são Kotlin puro: dá para testar sem celular.

## Categorias e antecedências

"Véspera" é o dia anterior às 20h. Os avisos por dias saem às 9h. Tudo é editável em Ajustes.

| Gaveta | Modo padrão (v2) | Antecedências |
| --- | --- | --- |
| Contas | Em etapas | Luz, água, gás, internet, celular: 2 dias. Aluguel, condomínio, cartão, parcelas, empréstimo: 3 dias. Assinaturas: 3 dias. Fim de teste grátis: 2 dias. A receber: no dia. Outras contas: 2 dias |
| Saúde | Em etapas | Consulta e exame: véspera + 2h antes. Preparo/jejum: véspera. Resultado: no dia. Remédio: na hora. Remédio acabando/receita: 5 dias. Retorno: 14 dias. Vacina: 7 dias. Exames anuais: 30 dias |
| Veículo | Em etapas | IPVA: 5 dias. Licenciamento: 15 dias. Seguro: 30 dias. Troca de óleo: 7 dias. Revisão: 14 dias. Multa: 5 dias |
| Documentos | Em etapas | CNH: 60 dias. RG, passaporte, título: 90 dias. Imposto de Renda: 30 e 7 dias. Prova de vida: 30 dias. Recadastramento: 30 dias. Certificados (NR-10): 60 dias. Contrato de aluguel: 60 dias |
| Seguros e garantias | Em etapas | Seguros: 30 dias. Plano de saúde: 15 dias. Garantia: 30 dias. Devolução: 2 dias. Assistência técnica: no dia |
| Casa | Em etapas | Gás e filtro: 7 dias. Ar-condicionado, dedetização, caixa d'água: no dia, a cada 6 meses. Lixo: véspera. Visita técnica e entrega: véspera + 1h |
| Família e escola | Em etapas | Aniversários: 3 dias + no dia. Reunião escolar: véspera. Matrícula: 30 dias. Material: 14 dias. Mensalidade: 3 dias. Prova dos filhos: 3 dias. Buscar criança: 30 min |
| Pets | Em etapas | Vacina: 7 dias. Vermífugo/antipulgas: no dia. Banho e tosa: véspera. Ração: 3 dias |
| Trabalho e estudos | Em etapas | Plantão: véspera. Férias: 30 dias. Prazos, provas, inscrições: 3 dias. Concurso: 7 dias |
| Viagens e eventos | Em etapas | Voo/ônibus: 24h + 3h. Cancelar hotel: 2 dias. Ingressos: véspera. Documentos de viagem: 30 dias |
| Livre | Em etapas | Na data e hora faladas |

## Decisões

- **Nada é salvo sem confirmação**, por voz ou por botão. Apagar por voz também pede confirmação.
- **Sem permissão de internet.** O reconhecimento de voz é do Android e pode usar a internet do Google se o português offline não estiver instalado.
- **Todo lembrete avisa na hora marcada.** Antecedências que já passaram ao salvar são descartadas; a da hora, nunca. Hora que passou há até 10 minutos avisa assim que salva.
- **Aviso em etapas (padrão em todas as gavetas):** na hora, notificação e fala; sem resposta em 30 s, vira alarme de tela cheia; repete a cada 5 min, até 3 vezes. Tudo ajustável; "só falar" por gaveta.
- **Silêncio das 22h às 7h:** só vibra e notifica; Saúde continua com alarme.
- **Alarme do tipo despertador** (`setAlarmClock`), que a economia de bateria não segura.
- **Prazo em cima:** se a antecedência já passou, avisa na manhã seguinte e no dia.
- **Hora sem período:** de 1 a 5 vira tarde ("às 3" = 15h).
- **Só um alarme por lembrete no Android:** ao tocar, programa o próximo.
- **Dia 31 em mês curto** vira o último dia do mês e volta para 31 no mês seguinte.
- **IA no futuro:** o encaixe `ParserIA` já existe, desativado.

## Estado atual

Versão 2 pronta para teste no celular (dezembro de 2026). Etapas 1 a 7 feitas; a 8 (leitura de boleto e histórico de valores) ficou para depois. Detalhes, testes e roteiro de teste no aparelho em `RELATORIO-v2.md`. A versão 1 está em `RELATORIO.md`.

### O que entrou na versão 2

- Diagnóstico (em Configurações): permissões, próximos alarmes, últimos 50 eventos, "Testar aviso em 1 minuto"; guia de bateria por marca
- Cadastro falado no primeiro uso: nome, nome e voz da assistente, tamanho da letra, fala devagar, cidade, hora de acordar e de sair, aniversário (nunca a idade)
- Tela inicial nova: saudação grande, microfone amarelo com ondas, cores conforme a hora, atalhos para as gavetas
- Resumo do dia na hora de acordar e aviso 15 minutos antes de sair (guarda-chuva, casaco, água)
- Widget com microfone e próximo lembrete

## Pendências

- [ ] Testar no celular: microfone, voz, alarme com tela bloqueada e reinício do aparelho
- [ ] Conferir a economia de bateria no aparelho (Xiaomi, Samsung e Motorola têm ajustes próprios)
- [ ] Um lembrete com vários horários irregulares no mesmo dia
- [ ] "Quinto dia útil"
- [ ] Backup e restauração em arquivo, para troca de celular
- [ ] Alertas do INMET no aviso de saída
- [ ] Etapa 8: leitura de boleto (ML Kit) e aviso de conta 20% mais cara
- [ ] Responder por voz com a tela bloqueada sem abrir o alarme
- [ ] Chave de assinatura definitiva e revisão das permissões antes da Play Store

Voltar para: [[Projetos]] · [[Lembra Aí]]
