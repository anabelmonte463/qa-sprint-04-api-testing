# Projeto 4 - Testes de API do Urban.Grocers

## 📌 Contexto
Este projeto faz parte do **4º Sprint do Bootcamp de QA da TripleTen**.  
O objetivo é **testar os novos recursos da API** do **Urban.Grocers**, projetando testes, executando-os no **Postman** e reportando possíveis bugs no **Jira**.

---

## 🆕 Requisitos dos Novos Recursos

### 1. Trabalho com Kits
- **Endpoint:** `POST /api/v1/kits/{id}/products`  
- **Descrição:** Permite adicionar produtos a um kit existente.  
- **Regra:**  
  - O endpoint deve retornar **400 Bad Request** quando a lista resultante de produtos (não as quantidades cumulativas) **exceder 30 itens**.  
- **Referência:** Seção **Main.Kits** no apiDoc.

---

### 2. Trabalho com Serviços de Entrega
- **Endpoint:** `POST /order-and-go/v1/delivery`  
- **Descrição:** Permite verificar se o serviço de entrega **Order and Go** está disponível e calcular o preço do envio.  
- **Referência:** Seção **Couriers (Serviços de entrega)** no apiDoc.  

---

## 🎯 Objetivo da Tarefa
1. **Analisar a documentação da API** no apiDoc.  
2. **Projetar testes** em formato de checklist para os novos endpoints.  
3. **Executar os testes** no **Postman**.  
4. **Reportar bugs** encontrados no **Jira**.  
5. **Compartilhar o checklist** em uma planilha do Google, no modelo fornecido.  

---

## 🧩 Checklist de Testes

### 🔹 Kits
- [ ] Validar adição de produto válido em kit existente.  
- [ ] Validar adição de múltiplos produtos sem ultrapassar limite de 30.  
- [ ] Validar erro `400 Bad Request` ao adicionar produtos que ultrapassem 30 no total.  
- [ ] Validar resposta com kit inexistente (`404 Not Found`).  
- [ ] Validar resposta com ID de produto inválido.  

### 🔹 Serviços de Entrega (Order and Go)
- [ ] Validar cálculo de entrega com endereço válido.  
- [ ] Validar disponibilidade do serviço em área atendida.  
- [ ] Validar mensagem de erro em área não atendida.  
- [ ] Validar cálculo correto do preço de envio conforme requisitos.  
- [ ] Validar resposta com formato inválido de endereço (`400 Bad Request`).  

---

## 🧪 Ferramentas Utilizadas
- **Postman** → execução de testes manuais nos endpoints.  
- **Google Sheets** → documentação do checklist (modelo compartilhado com opção *Qualquer um com o link → Pode comentar*).  
- **Jira** → reporte de bugs.  

---

## ✅ Entregáveis
- Checklist de testes documentado em **Google Sheets**.  
- Execução dos testes no **Postman**.  
- **Relatórios de bugs** registrados no Jira, caso necessário.  

---

👨‍💻 **Projeto desenvolvido durante o Bootcamp de QA da TripleTen.**
