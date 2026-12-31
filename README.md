# Planejamento 24h · protótipo

Protótipo navegável, sem nada funcional: os dados são exemplos e nada é salvo.

**Versão congelada em 31/12/2026** (branch `v1-congelado` no GitHub). Daqui para frente, pedidos novos entram como escopo, não direto no protótipo.

Link: https://henriquebicudo.github.io/prototipo-planejamento-24h/

No rodapé do menu lateral, "Ver o protótipo como" troca entre Aluno, Aluno novo, Mentor e Admin.

## Telas

### Aluno
| Tela | O que mostra |
|---|---|
| Principal | Recado do mentor, tarefa de agora com cronômetro, concluir (fiz / fiz em parte), metas do dia, compromissos e combinados da semana |
| Notícias | Mural da equipe e dos mentores |
| Cronograma | Dia com marcação não fez / fez / fez em parte, relatar imprevisto, semana com marcação e gráfico de produtividade, dias anteriores em % |
| Redação | Envio com foto da proposta e da redação, limite por semana, evolução, histórico, erros que mais aparecem |
| Discursivas | Envio com foto do enunciado e das respostas, limite por semana, evolução, corrigidas |
| Objetivas | Registro do dia (assuntos da lista da UEL), erros por tipo e motivo, regra dos 40%, evolução, registros anteriores ordenáveis por % de erro |
| Simulados | Envio com arquivos, total e acertos, cada questão errada com matéria, assunto e motivo, evolução, assuntos errados, histórico, correções |
| Literatura | Obras por período, capítulos com resumo, questões e "o que entendi" (texto ou áudio) |
| Lista de revisão | Assuntos que entraram pelos erros, adicionar assunto por conta própria |
| Materiais | Materiais extras por matéria |
| Meus vestibulares | Dados de cada prova, assuntos que mais caem, edital, provas antigas |
| Desempenho | Evolução por tipo, por matéria, assuntos que mais erra (simulados + listas) |
| Mensagens | Chat com texto, áudio, vídeo e PDF |
| Encontros | Próximo encontro, agendar nos horários livres do mentor (trava de 15 dias), anteriores |
| Ajustes | Perfil, atendimento inicial, técnica de prova, conta e notificações |
| Notificações | Avisos do sistema |

### Aluno novo
| Tela | O que mostra |
|---|---|
| Primeiro acesso | 4 passos: conta, atendimento inicial, primeiro simulado (define Iniciante ou Com base), primeiro encontro |
| Dia 1 | Primeiros passos e como as abas ficam sem dados |

### Mentor
| Tela | O que mostra |
|---|---|
| Meus alunos | Situação de cada aluno, o que precisa de atenção hoje, próximos encontros, publicar notícia |
| Ficha do aluno | Semana editável com o que o aluno marcou, metas do dia, recado, combinados, edital por vestibular, assuntos que mais erra |
| Correções | Fila de redações, discursivas e simulados; devolver correção com nota, erros e comentário |
| Agenda | Horários livres cadastrados à mão e encontros marcados |

### Admin
| Tela | O que mostra |
|---|---|
| Alunos e mentores | Todos os alunos, filtro por mentor, transferir aluno (um mentor por aluno), convidar aluno |
| Configurações | Limites por semana, regra dos 40%, nível pelo 1º simulado, intervalo entre encontros, listas de assuntos por vestibular |

## Arquivos
- `index.html`: o protótipo
- `telas-para-figma.html`: as 33 telas em versão estática, para importar no Figma com o plugin html.to.design
