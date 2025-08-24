# RAG Chatbot con Groq + Pinecone

Un chatbot inteligente que utiliza **Retrieval-Augmented Generation (RAG)** para consultar CVs en formato PDF/TXT, proporcionando respuestas precisas basadas en el contenido de los documentos.

## 🚀 Características

- **Indexación automática**: Procesa documentos PDF/TXT y genera embeddings vectoriales
- **Búsqueda semántica**: Utiliza Pinecone para recuperación eficiente por similaridad
- **IA conversacional**: Powered by Groq (Llama3-8b-8192) para respuestas naturales
- **Interfaz amigable**: UI en Gradio con tema personalizado y controles avanzados
- **Trazabilidad**: Muestra fuentes y scores de relevancia para cada respuesta

## ⚡ Inicio Rápido

### 1. Instalación
```bash
pip install sentence-transformers pinecone-client groq pypdf gradio langchain-text-splitters tqdm
```

### 2. Configuración de APIs
Configura las siguientes variables de entorno:
- `GROQ_API_KEY` → [Obtener en Groq Console](https://console.groq.com/keys)
- `PINECONE_API_KEY` → [Obtener en Pinecone](https://app.pinecone.io/)

### 3. Uso
1. **Indexar documentos**: Sube tus CVs (.pdf/.txt) y presiona "🔄 Reindexar"
2. **Consultar**: Haz preguntas como "¿Qué experiencia tiene en Python?" o "¿Qué estudios completó?"
3. **Revisar fuentes**: Verifica los pasajes recuperados con sus scores de relevancia

## 🏗️ Arquitectura

```
Usuario → Pregunta → Búsqueda Vectorial (Pinecone) → Contexto → Groq → Respuesta
```

### Componentes Principales

- **Embeddings**: SentenceTransformers (`all-MiniLM-L6-v2`)
- **Vector Store**: Pinecone (serverless, métrica cosine)
- **LLM**: Groq Llama3-8b-8192
- **Chunking**: RecursiveCharacterTextSplitter (200 chars, overlap 25)
- **UI**: Gradio con tema Indigo

## ⚙️ Parámetros Configurables

| Parámetro | Descripción | Recomendado |
|-----------|-------------|-------------|
| **Top-K** | Número de pasajes recuperados | 4-6 |
| **Temperature** | Creatividad del modelo (0=determinista, 1=creativo) | 0.2-0.4 |
| **Top-p** | Diversidad léxica (nucleus sampling) | 0.9 |
| **Max Tokens** | Longitud máxima de respuesta | 256-512 |

### Presets Recomendados
- **RAG Factual**: Top-K=5, Temperature=0.3, Top-p=0.9, Max Tokens=400
- **Respuestas Cortas**: Top-K=3, Temperature=0.2, Max Tokens=200
- **Más Detalle**: Top-K=7, Temperature=0.4, Max Tokens=600

## 📁 Estructura del Proyecto

```
.
├── TP2_CSALINAS_Chat_Bot_GROQ.ipynb  # Notebook principal
└── /content/cv/                       # Documentos CV
    ├── CV_Ejemplo_Bio.pdf
    └── otros_cvs.pdf|txt
```

## 🔧 Funciones Principales

### Indexación
- `read_pdf()` / `read_txt()`: Extracción de texto
- `chunk_text()`: División inteligente de documentos
- `upsert_documents_from_dir()`: Indexación masiva con embeddings

### Recuperación
- `retrieve()`: Búsqueda por similaridad vectorial
- `build_context()`: Construcción del contexto para el LLM

### Chat
- `chat_fn()`: Integración completa RAG + Groq
- Manejo de historial conversacional
- Respuestas exclusivamente basadas en contexto

## 🔒 Seguridad

- ✅ Variables de entorno para API keys
- ✅ Sin hardcodeo de credenciales
- ✅ Validación de inputs de usuario
- ❌ No imprimir claves en outputs

### En caso de filtración de claves:
```bash
# Rotar claves en proveedores
# Limpiar historial git
git checkout main && git pull
NEW_ROOT=$(git commit-tree HEAD^{tree} -m "Clean history")
git reset --hard "$NEW_ROOT"
git push -f origin main
```

## 🐛 Troubleshooting

| Problema | Solución |
|----------|----------|
| `401 Invalid API Key` | Verificar `GROQ_API_KEY` |
| Índice Pinecone no ready | Esperar `status.ready == True` |
| PDF sin texto | Convertir a texto o usar .txt |
| Respuestas genéricas | Aumentar Top-K, revisar documentos |
| Respuestas cortadas | Incrementar Max Tokens |

## 📊 Métricas y Monitoreo

- **Scores de similaridad**: 0.0-1.0 (mayor = más relevante)
- **Pasajes recuperados**: Trazabilidad completa por archivo
- **Tokens utilizados**: Optimización de costos y latencia

---

**🎓 Proyecto desarrollado para curso de NLP2 - CEIA UBA**