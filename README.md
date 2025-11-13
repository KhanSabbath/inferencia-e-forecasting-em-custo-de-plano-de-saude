# inferencia-e-forecasting-em-custo-de-plano-de-saude

Este modelo analisa  100k rows e 54 colunas de propiedades de uma população. Após o tratamento dos dados, o modelo busca aplicar modelos de inferência sobre o banco de dados para entender a relação entre as dimensões do banco de dados. Além disso, o modelo usará de MLs para fazer um forecasting do melhor preço de plano saúde.

## Sobre os dados

Abaixo, uma cola das abreviações usadas como nome das dimensões:

Este arquivo contém :
Linhas: 100,000
Colunas:   54

1. Demographics & Socioeconomic:
person_id, age, sex, region, urban_rural, income, education, marital_status, employment_status, household_size, dependents

2. Lifestyle & Habits:
bmi, smoker, alcohol_freq, exercise_frequency, sleep_hours, stress_level

3. Health & Clinical:
hypertension, diabetes, copd, cardiovascular, cancer_history, kidney_disease, liver_disease, arthritis, mental_health, chronic_count, systolic_bp, diastolic_bp, ldl, hba1c, risk_score, is_high_risk

4. Healthcare Utilization & Procedures:
visits_last_year, hospitalizations_last_3yrs, days_hospitalized_last_3yrs, medication_count, proc_imaging, proc_surgery, proc_psycho, proc_consult_count, proc_lab, had_major

5. Insurance & Policy:
plan_type, network_tier, deductible, copay, policy_term_years, policy_changes_last_2yrs, provider_quality

6. Medical Costs & Claims:
annual_medical_cost, annual_premium, monthly_premium, claims_count, avg_claim_amount, total_claims_paid

## Meu fluxograma

flowchart TD
    A[Início] --> R(Estudar o problema)
    R --> |Criar projeto| B(Estruturar pastas)
    B --> |Download| G(Data)
    G --> H[Raw]
    H -->|Cortar| W[20% Dados de Validação]
    H -->|Cortar| Z[80% Dados de Treinamento]
    Z --> I[processed]
    G --> J[Post-prosseced]
    I --> |tratamento tipo:| M[Valores nulos]
    I --> |tratamento tipo:| S[Limpeza]
    I --> |tratamento tipo:| T[Missing data]
    I --> |tratamento tipo:| U[normalização]
    I --> |tratamento tipo:| V[codificando variáveis categôricas]
    N[codando] -->C(uv venv)
    C -->|Instalar| Z1[Python]
    C -->|Instalar| D[matplotlib]
    C -->|Instalar| E[Pandas]
    C -->|Instalar| F[seaborn]
    C -->|Instalar| K[numpay]
    C -->|Instalar| L[sklearn]
    C -->|Instalar| Z3[ipykernel]
    C -->|Instalar| Z4[ipython]
    Z1 -->Z2[Importar todas as bibliotecas]
    D --> Z2
    E --> Z2
    F --> Z2
    K --> Z2
    L --> Z2