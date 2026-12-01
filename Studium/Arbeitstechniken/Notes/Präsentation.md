# Folie 1
- **Leitfrage:** Wie effizient & stabil ist Training Neuronaler Netze mit mixed-precision `bfloat16`?
- Was ist `FP32` & `bfloat16`.
# Folie 2
- **Effizient:** Geringer Speicherbedarf für Tensoren & höhere Rechendurchsätze.
- **Stabilität:** Breiter Exponentenbereich reduziert Overflow/Underflow-Risiken im Vergleich zu FP16 & vereinfacht Training ohne Loss-Scaling.
# Folie 3
- **Grenzen:** Rundungsgenauigkeit & numerisch empfindliche Operationen/Reduktionen, bei denen `FP32` -Anteile oder -Akkumulationen weiterhin relevant sind.
- **Fazit:** Kernaussage auf Leitfrage bezogen.
# Folie 4
- **Literaturverzeichnis:**
	- https://arxiv.org/abs/1710.03740
	- https://arxiv.org/abs/1905.12322
	- https://arxiv.org/abs/2010.06192
	- https://arxiv.org/abs/2405.03637
	- https://arxiv.org/abs/2602.10605