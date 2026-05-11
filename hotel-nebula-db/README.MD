# 🏨 Hotel Nebula — Banco de Dados Não Relacional

## 📁 Estrutura do Projeto e Decisões Técnicas

O projeto foi modelado utilizando conceitos de **banco de dados orientado a documentos**, com foco em **flexibilidade, escalabilidade e consistência histórica**, atendendo às necessidades operacionais de um sistema de gestão hoteleira moderno.

### 🧠 Modelagem Híbrida
Foi adotada uma abordagem híbrida, utilizando:
- **Documentos embutidos**, como os serviços consumidos durante a hospedagem, para melhorar a performance de leitura.
- **Referências com snapshots**, especialmente nas reservas, registrando dados essenciais do hóspede no momento da reserva para preservar o histórico mesmo em caso de alterações futuras no cadastro.

Essa estratégia garante integridade histórica sem abrir mão da flexibilidade característica de bancos NoSQL.

### 🛠️ Normalização Seletiva
As informações foram organizadas em **coleções independentes**, permitindo consultas gerenciais eficientes e reduzindo redundâncias desnecessárias. As coleções do projeto são:

- hospedes  
- quartos  
- reservas  
- hospedagens  
- pagamentos  
- funcionarios  
- feedbacks  

Essa separação facilita análises como faturamento, ocupação, satisfação dos clientes e desempenho operacional.

### 🔐 Gestão da Operação
A coleção de funcionários foi estruturada considerando **cargos, turnos e status de atividade**, permitindo futuras extensões para controle de permissões, auditoria de ações e gestão de equipes.

---

## 🔌 Coleções e Modelagem

### 1️⃣ Hóspedes e Quartos

**Hóspedes**  
Armazena dados cadastrais dos clientes, possibilitando múltiplas reservas, histórico de estadias e relacionamento com feedbacks.

**Quartos**  
Descreve a infraestrutura do hotel, incluindo:
- categorias (Standard, Executivo, Luxo, Luxo Premium)
- capacidade
- características (banheira, vista, varanda, etc.)
- status operacional (disponível, ocupado, manutenção)

---

### 2️⃣ Reservas e Hospedagens

**Reservas**  
Representam a intenção de estadia, ligando hóspedes e quartos, contendo:
- datas previstas
- status da reserva
- snapshot dos dados do hóspede

Essa abordagem evita inconsistências causadas por alterações futuras no cadastro.

**Hospedagens**  
Registram a estadia real, incluindo:
- check-in e check-out efetivos
- serviços consumidos durante o período (café da manhã, spa, lavanderia, etc.)

Os serviços são armazenados como **subdocumentos**, pois fazem sentido apenas dentro do contexto da hospedagem.

---

### 3️⃣ Financeiro e Feedback

**Pagamentos**  
Responsável pelo controle financeiro, armazenando:
- valor final da hospedagem
- forma de pagamento (Pix, cartão)
- data e status da transação

Essa separação facilita relatórios financeiros e análises de faturamento por período.

**Feedbacks**  
Coleção destinada às avaliações dos clientes, contendo:
- nota
- comentário
- referência ao hóspede e ao quarto

Manter os feedbacks em coleção própria permite crescimento ilimitado e análises de satisfação detalhadas.

---

## 💻 Tecnologias e Ferramentas Utilizadas

- 📄 **JSON**  
- 🍃 **MongoDB (lógica e modelagem)**  
- 💻 **Visual Studio Code**  
- 🐙 **Git e GitHub**

---

## 🎯 Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de **organizar o ecossistema de dados do Hotel Nebula**, substituindo informações dispersas em planilhas e registros informais por uma estrutura coesa e escalável.

A arquitetura proposta é capaz de suportar desde operações básicas, como reservas e check-in, até análises mais complexas, como faturamento, ocupação e satisfação dos clientes. Além disso, o modelo serve como base sólida para futuras expansões, incluindo o desenvolvimento de uma **API de gestão hoteleira** e integração com sistemas analíticos.

---

👨‍💻 *Desenvolvido por Ian Eduardo*