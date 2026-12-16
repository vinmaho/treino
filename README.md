# Treino do casal

Ficha de treino de 5 dias com animações, login pelo Firebase do escritório e acompanhamento ao vivo.

- Login: mesmo e-mail e senha do sistema do escritório (só os dois e-mails liberados).
- **Iniciar treino** registra o horário de início; marcar o último exercício (ou tocar em **Finalizar treino**) abre a confirmação e registra o horário de término.
- O outro vê o andamento em tempo real, e os últimos treinos ficam no histórico.

## Configuração (uma vez)
1. Firebase › Firestore › Regras: cole o conteúdo de `firestore-treino.rules` dentro do bloco `match /databases/{database}/documents` e publique.
2. Firebase › Authentication › Configurações › Domínios autorizados: adicione `vinmaho.github.io`.
3. GitHub › Settings › Pages: Source "Deploy from a branch", branch `main`, pasta `/ (root)`.
