# 📘 Innovaton_DJ

Este proyecto contiene una serie de notebooks y utilidades diseñadas para procesar, transformar y preparar datos jurídicos relacionados con Procedimientos Administrativos de la CGR (Contraloría General de la República), con el fin de usarlos en sistemas de Fine-Tuning y RAG (Retrieval-Augmented Generation).

## 🚀 Funcionalidades principales

- 🔓 Descompresión automática
Permite descomprimir archivos en formatos .zip, .tar.gz y .tar.bz2.

- 📑 Generador de Pares Q&A (v57 corregido)
Convierte resoluciones y documentos jurídicos en pares de Pregunta → Respuesta, listos para alimentar modelos de IA.

- 🔄 Conversor a formatos de Fine-Tuning (v3.0)
Transforma los datos en estructuras compatibles con el entrenamiento supervisado en modelos de lenguaje.

- 🌐 Generador de ejemplos HTML (v1.0)
Crea páginas con ejemplos de Q&A para revisión manual y visualización de datos antes del fine-tuning.

## 📦 Requisitos

- Python 3.9+
- Dependencias principales:
```
pip install PyMuPDF
pip install chromadb
pip install google-generativeai
```
- Otros paquetes estándar: os, tarfile, zipfile, etc.

## ⚙️ Uso rápido

- Descomprimir documentos:
```
decompress_file("ruta/archivo.zip", "destino/")
```
- Generar dataset de Q&A:
```
ejecutar_produccion()
```
- Convertir datos a formato Fine-Tuning:
```
quick_convert()
```
- Generar ejemplos HTML:
```
quick_html_examples()
```
## 📂 Estructura esperada
- pdfs/ → Carpeta con resoluciones a procesar.
- outputs/ → Carpeta donde se guardan datasets Q&A y archivos convertidos.
- html_examples/ → Ejemplos en formato web.

## 🎯 Objetivo
Facilitar la transformación de resoluciones jurídicas en datasets estructurados para IA, con enfoque en:

- Transparencia en la preparación de datos.
- Estandarización para modelos de fine-tuning.
- Automatización de tareas repetitivas en el ámbito jurídico.
