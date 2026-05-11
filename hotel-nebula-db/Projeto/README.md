## 📚 Coleções e Descrição

### 👤 Funcionarios
Armazena dados dos profissionais que atuam no hotel, como cargo e turno.

### 🛏️ Quartos
Contém informações sobre os quartos disponíveis, incluindo tipo, capacidade, valor da diária e características (ex: vista para o mar, banheira).

### 📅 Reservas
Representa as reservas realizadas pelos hóspedes, com datas de entrada e saída previstas, status e referência ao quarto.

### 🧳 Hospedagens
Armazena a estadia efetiva do cliente, incluindo check-in, check-out e serviços consumidos durante a hospedagem.

### 💳 Pagamentos
Registra os pagamentos das hospedagens, contendo valor, forma de pagamento, status e data.

### ⭐ Feedbacks
Guarda avaliações e comentários feitos pelos clientes após a hospedagem.

---

## 🧠 Decisões de Modelagem

- O modelo adotado prioriza **flexibilidade e escalabilidade**
- Dados relacionados a uma mesma experiência (como serviços consumidos) são armazenados como **subdocumentos**
- Avaliações e pagamentos são mantidos em coleções próprias para facilitar análises futuras
- A estrutura permite histórico de dados sem perda de informações

---

## 📊 Possíveis Consultas
Com esta estrutura, é possível responder perguntas como:
- Quais quartos possuem determinadas características?
- Quais períodos possuem maior número de reservas?
- Quanto o hotel faturou em um determinado mês?
- Quais clientes realizaram mais avaliações?

---

## ✅ Considerações Finais
Este projeto representa a **fundação de um sistema de gestão hoteleira**, permitindo futura expansão para APIs, dashboards administrativos e integração com outros sistemas.

A modelagem não relacional adotada oferece a flexibilidade necessária para acompanhar o crescimento do Hotel Nebula e a diversidade de seus dados.

---

📘 **Projeto desenvolvido para fins acadêmicos**