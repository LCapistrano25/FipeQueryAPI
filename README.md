# FIPE Query API

API em Django que consulta veículos da Tabela FIPE e prevê o preço com um modelo de machine learning. Acompanha uma interface web simples para usar os filtros e a previsão.

## O que faz

- Lista veículos com filtros por marca, modelo, combustível, câmbio, ano e motor
- Ordena por preço, ano ou motor, com paginação
- Preenche os filtros de forma dependente: os modelos mudam conforme a marca escolhida
- Prevê o preço de um veículo a partir das suas características

## Tecnologias

Python 3.11 · Django 5 · Django REST Framework · django-filter · Scikit-learn · Pandas · SQLite · JavaScript

## Como rodar

```bash
git clone https://github.com/LCapistrano25/FipeQueryAPI.git
cd FipeQueryAPI

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz:

```env
SECRET_KEY=troque-por-uma-chave-sua
DEBUG=True
```

Inicie a API:

```bash
python manage.py migrate
python manage.py runserver
```

O repositório já traz um banco SQLite com cerca de 50 mil veículos e o modelo treinado, então a consulta e a previsão funcionam sem nenhum passo extra.

Para usar a interface, rode em outro terminal e abra `http://127.0.0.1:5500/interface.html`:

```bash
cd frontend
python -m http.server 5500
```

## Endpoints

| Método e rota | Descrição |
|---|---|
| `GET /api/v1/fipe/car/` | Veículos, com filtros e ordenação |
| `GET /api/v1/fipe/car/brands/` | Marcas |
| `GET /api/v1/fipe/car/models/` | Modelos |
| `GET /api/v1/fipe/car/fuel_types/` | Combustíveis |
| `GET /api/v1/fipe/car/gear_types/` | Câmbios |
| `GET /api/v1/fipe/car/years/` | Anos |
| `GET /api/v1/fipe/car/engine_sizes/` | Motores |
| `POST /api/v1/predict/car/` | Previsão de preço |

Exemplo de previsão:

```json
{
  "consult_year": 2025,
  "year": 1997,
  "engine": 1.6,
  "brand": "Honda",
  "model": "Civic Sedan EX/ EXS 1.6 Mec. 4p",
  "fuel": "Gasoline",
  "gear": "manual"
}
```

Os textos precisam ser iguais aos da base. Use as rotas de lista para consultar os valores aceitos.

## Modelo de previsão

A API usa uma **árvore de decisão** (`DecisionTreeRegressor`). No estudo, ela foi comparada com Random Forest, HistGradientBoosting e Voting Regressor, usando MAE, MSE, RMSE e R². O treino e a comparação estão no [notebook do Colab](https://colab.research.google.com/drive/1fOE4rKyNI0M5bBQaPE2lnsgPoXRbQnIO?usp=sharing).

## Sobre o projeto

Projeto final da disciplina de Inteligência Artificial, do curso de Engenharia de Software da UniCatólica.
