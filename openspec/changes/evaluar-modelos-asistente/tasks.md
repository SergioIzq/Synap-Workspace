## 1. Backend (back)

- [ ] 1.1 Proyecto `Synap.AssistantEval` con datos inventados en memoria y hora fija; comprobar que no se incluye en la imagen y que la clave no aparece en ninguna salida
- [ ] 1.2 Casos y reglas de puntuación, con tests de las reglas sobre respuestas correctas, inventadas, con acciones de más y con afirmaciones falsas
- [ ] 1.3 Ritmo, espera ante el límite, guardado por caso y reanudación, con tests sin red
- [ ] 1.4 Informe por modelo: casos superados, fallos, peticiones, tokens con y sin caché y tiempo
- [ ] 1.5 Ejecutar con el modelo actual y el orden actual del prompt, como referencia
- [ ] 1.6 Mover la fecha y hora al final del prompt, con tests del orden y de que el comienzo es idéntico entre preguntas y pasos, y volver a evaluar el modelo actual
- [ ] 1.7 Ejecutar con `openai/gpt-oss-120b` y `openai/gpt-oss-20b`, y leer las respuestas
- [ ] 1.8 Aplicar la regla del diseño y guardar `resultados.md` en el change con las cifras y la decisión
- [ ] 1.9 Solo si se cambia de modelo: actualizar el valor por defecto en todos sus sitios, incluido `docker-compose.yml`, probar la clasificación de capturas y revisar `GROQ_MODEL` en el servidor
- [ ] 1.10 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde
