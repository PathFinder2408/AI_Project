# AI_Project — Sistema de Recomendación con GitHub Copilot

Repositorio desarrollado para la **Actividad Formativa: GitHub Copilot** (INACAP), orientada a explorar tendencias emergentes en inteligencia artificial utilizando **GitHub Copilot** como asistente práctico de programación en Python.

- **Autor:** Francisco Santander (`PathFinder2408`)
- **Repositorio:** `https://github.com/PathFinder2408/AI_Project`
- **Lenguaje y librerías:** Python 3.12, `numpy`, `pandas`, `scikit-learn`

---

## Estructura del repositorio

```text
AI_Project/
├── screenshots/
│   ├── 01_github_copilot_free.png
│   ├── 02_github_dashboard.png
│   ├── 03_crear_repositorio.png
│   ├── 04_repositorio_inicial.png
│   ├── 05_clonacion_y_codigo.png
│   └── 06_ejecucion_y_git_push.png
├── .gitignore
├── LICENSE
├── README.md
├── products.csv
├── recommendation_system.py
└── requirements.txt
```

---

## Documentación detallada del proceso seguido

### 1. Acceso a GitHub y habilitación de GitHub Copilot (Pasos 1 al 5)

1. Se ingresó al portal oficial [https://github.com/](https://github.com/) con la cuenta personal validada (`PathFinder2408`).
2. En la configuración de **GitHub Copilot** (`Settings > Copilot`), se verificó la activación de la alternativa gratuita (**GitHub Copilot Free**, $0 USD/mes), dejando habilitadas las sugerencias en línea (*Inline suggestions*), *Copilot Chat* y la integración con **Visual Studio Code**.

![Configuración activa de GitHub Copilot Free](screenshots/01_github_copilot_free.png)

3. Una vez validado el correo electrónico e iniciada la sesión, se accedió al panel principal (**Dashboard**) de GitHub para comenzar la creación del proyecto.

![Panel principal de GitHub con sesión iniciada](screenshots/02_github_dashboard.png)

---

### 2. Creación y configuración del repositorio en GitHub (Pasos 6 al 10)

1. Desde el panel de GitHub se seleccionó la opción **New** (`Create a new repository`).
2. Se asignó el nombre **`AI_Project`** bajo el propietario `PathFinder2408`.
3. Se configuró la visibilidad en **Public** para permitir la revisión directa mediante enlace.
4. Se inicializó el repositorio incorporando:
   - Archivo **`README.md`** inicial.
   - Plantilla **`.gitignore`** para **Python**.
   - Licencia **MIT License**.

![Formulario de creación del repositorio AI_Project](screenshots/03_crear_repositorio.png)

5. Al confirmar en **Create repository**, quedó desplegado el repositorio remoto en la rama `main` con su commit base.

![Repositorio AI_Project recién creado en GitHub](screenshots/04_repositorio_inicial.png)

---

### 3. Clonación local e implementación con GitHub Copilot (Pasos 11 al 13)

1. En el entorno local se clonó el repositorio desde la terminal integrada mediante HTTPS:

```bash
git clone https://github.com/PathFinder2408/AI_Project.git
cd AI_Project
```

2. Se creó el archivo `recommendation_system.py` junto con el conjunto de datos `products.csv` (45 registros distribuidos en tres categorías de productos según tres atributos numéricos: `feature1`, `feature2` y `feature3`).
3. Con apoyo de **GitHub Copilot**, se estructuró un flujo clásico de clasificación supervisada con **K-Nearest Neighbors (`KNeighborsClassifier`, `k=5`)**:
   - Carga del dataset `products.csv` con `pandas`.
   - Separación de variables predictoras (`feature1`, `feature2`, `feature3`) y etiqueta objetivo (`label`).
   - División en entrenamiento (80 %) y prueba (20 %) usando `train_test_split(test_size=0.2, random_state=42)`.
   - Entrenamiento del clasificador `KNeighborsClassifier(n_neighbors=5)` y cálculo de exactitud (`accuracy_score`).
   - Definición de la función `recommend(product_features)` evaluada con el vector de ejemplo `[1.0, 2.0, 3.0]`.

![Código de recommendation_system.py en el editor](screenshots/05_clonacion_y_codigo.png)

---

### 4. Ejecución, Commit y Push al repositorio remoto (Pasos 14 al 16)

1. Se verificó localmente el funcionamiento del modelo ejecutando:

```bash
python recommendation_system.py
```

Resultado obtenido en consola:

```text
Accuracy: 100.00%
Recommended Product: ['Tecnologia_Smart']
```

2. Una vez documentado el procedimiento en este `README.md`, se registraron y enviaron los cambios a la rama `main` del repositorio remoto en GitHub:

```bash
git add .
git commit -m "Add recommendation system example"
git push -u origin main
```

![Ejecución del modelo y comandos Git en terminal](screenshots/06_ejecucion_y_git_push.png)

---

## Cómo ejecutar el proyecto localmente

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/PathFinder2408/AI_Project.git
   cd AI_Project
   ```
2. Instalar las dependencias necesarias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecutar el sistema de recomendación:
   ```bash
   python recommendation_system.py
   ```

---

## Referencias consultadas

- GitHub. *GitHub Copilot Documentation*. [https://docs.github.com/en/copilot](https://docs.github.com/en/copilot)
- GitHub. *Getting Started with GitHub Copilot*. [https://docs.github.com/en/copilot/getting-started-with-github-copilot](https://docs.github.com/en/copilot/getting-started-with-github-copilot)
