# Documentação Técnica do Projeto

## 1. Fórmulas Matemáticas Utilizadas

Para garantir a precisão das métricas de saúde, a lógica de negócios foi isolada no objeto `Calculation`, utilizando fórmulas reconhecidas internacionalmente pela comunidade médica.

### A. Índice de Massa Corporal (IMC)
A fórmula padrão da OMS foi utilizada:
$$ IMC = \frac{peso (kg)}{altura (m)^2} $$

### B. Taxa Metabólica Basal (TMB)
Utilizou-se a equação de **Mifflin-St Jeor**, considerada atualmente uma das mais precisas para estimar o gasto calórico em repouso.

*   **Homens:**
    $$ TMB = (10 \times peso) + (6.25 \times altura_{cm}) - (5 \times idade) + 5 $$
*   **Mulheres:**
    $$ TMB = (10 \times peso) + (6.25 \times altura_{cm}) - (5 \times idade) - 161 $$

### C. Peso Ideal
Foi implementada a **Fórmula de Devine (1974)**, que calcula o peso ideal baseada na altura acima de 5 pés (152.4 cm).

*   **Homens:** $50kg + 2.3kg$ por polegada acima de 5 pés.
*   **Mulheres:** $45.5kg + 2.3kg$ por polegada acima de 5 pés.

### D. Necessidade Calórica Diária
Calculada multiplicando-se a TMB pelo **Fator de Atividade Física** selecionado pelo usuário:
*   Sedentário: 1.2
*   Levemente Ativo: 1.375
*   Moderadamente Ativo: 1.55
*   Muito Ativo: 1.725
*   Extremamente Ativo: 1.9

---

## 2. Modelo de Dados e Persistência

A persistência de dados foi implementada utilizando a biblioteca **Room** (abstração sobre o SQLite), garantindo que os dados permaneçam salvos mesmo após fechar o aplicativo.

### Entidade: `IMCRecord`
A tabela do banco de dados armazena um histórico completo e não apenas o IMC a cada registro.
*   **id:** Chave primária autogerada.
*   **timestamp:** Data e hora em formato Long (Epoch) para ordenação precisa.
*   **Entradas:** Peso, Altura, Idade, Sexo.
*   **Resultados Calculados:** IMC, Classificação Textual, TMB, Peso Ideal, Necessidade Calórica.
*   **Contexto:** Nível de atividade física escolhido no momento da medição.

### Camada de Acesso a Dados (DAO & Repository)
*   **IMCDao:** Interface que define as operações SQL. O método de leitura retorna um `Flow<List<IMCRecord>>`.
*   **Reatividade:** O uso de `Flow` permite que a UI (Interface do Usuário) seja atualizada automaticamente e em tempo real sempre que um novo registro é inserido ou deletado, sem a necessidade de recarregar a tela manualmente.

---

## 3. Arquitetura e Decisões de Design

O aplicativo segue estritamente o padrão **MVVM (Model-View-ViewModel)**.

1.  **Model (Data Layer):** Composta pelo `AppDatabase`, `IMCDao`, `IMCRepository` e o objeto utilitário `Calculation` e `CsvExporter`. Nenhuma lógica de Android (Contexto de UI) reside nas fórmulas matemáticas.
2.  **ViewModel:** O `IMCViewModel` atua como intermediário, expondo `StateFlows` para a UI e lidando com eventos de usuário (salvar, limpar histórico). Isso garante que o estado da tela sobreviva a rotações de dispositivo.
3.  **View (UI Layer):** Implementada 100% em **Jetpack Compose**. A navegação é gerida por um `NavHost`, permitindo transição fluida entre a Home, Detalhes, Histórico e Gráficos.

### Funcionalidade Extra: Exportação CSV
Foi implementado um `FileProvider` para permitir a exportação segura de arquivos. O app gera um arquivo `.csv` na pasta de cache e utiliza uma `Intent` com a flag `ACTION_SEND` para compartilhar o arquivo com outros apps (Gmail, WhatsApp, Drive), demonstrando interoperabilidade do sistema Android.

---

## 4. Melhorias Futuras

Para versões futuras do aplicativo, sugerem-se as seguintes evoluções:

1.  **Autenticação de Usuário:** Implementar login (Firebase Auth) para permitir múltiplos perfis de usuário no mesmo dispositivo.
2.  **Sincronização em Nuvem:** Integrar com Firebase Firestore ou API REST própria para fazer backup dos dados na nuvem, permitindo que o usuário troque de celular sem perder o histórico.
3.  **Notificações Push:** Implementar `WorkManager` para agendar lembretes locais semanais, incentivando o usuário a atualizar seu peso.
4.  **Integração com Wearables:** Leitura automática de passos ou calorias via Google Fit API / Health Connect.