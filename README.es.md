# Cifrado y Descifrado Matricial mediante el Método Hill Cipher

*[Read in English](README.md)*

Implementación algebraica y análisis del cifrado poligráfico de Lester S. Hill formulado como una transformación lineal biyectiva $T: (\mathbb{Z}_{26})^3 \rightarrow (\mathbb{Z}_{26})^3$.

**Autores:** Nicolás Acebal y Ghiorzi, Federico Alejandro Acevedo Haedo, María del Carmen Baigorria, Bárbara Jaqueline Bustos, Mónica Mariela Covinich

## Implementación Matemática
* **Invertibilidad Modular:** Verificación de la condición $\gcd(\det(A), 26) = 1$ ($\det(A) = 1$) para garantizar una correspondencia reversible uno a uno.
* **Encriptación y Descifrado por Gauss-Jordan:** Transformación de bloques de texto mediante $C = A \cdot M$ y obtención de la matriz inversa $A^{-1}$ por operaciones elementales por filas ($M = A^{-1} \cdot C$).
* **Análisis Espectral:** Evaluación de autovalores y autovectores ($A\mathbf{v} = \lambda\mathbf{v}$) para identificar subespacios invariantes bajo la transformación lineal.

## Contenido del Repositorio
* `report/Cifrado_Matricial_Hill_Cipher.pdf` — Informe Técnico Completo y Anexos (Español).
* `report/Hill_Cipher_Matrix_Cryptography_EN.pdf` — Informe Técnico Completo (Inglés).
* `README.md` — Documentación del proyecto en inglés.
