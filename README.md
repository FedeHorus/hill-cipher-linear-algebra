# Matrix Cryptography: Hill Cipher Linear Transformation Model

*[Leer en Español](README.es.md)*

Algebraic implementation and analysis of Lester S. Hill's polygraphic cipher formulated as a bijective linear transformation $T: (\mathbb{Z}_{26})^3 \rightarrow (\mathbb{Z}_{26})^3$.

**Authors:** Nicolás Acebal y Ghiorzi, Federico Alejandro Acevedo Haedo, María del Carmen Baigorria, Bárbara Jaqueline Bustos, Mónica Mariela Covinich

## Core Mathematical Implementation
* **Modular Invertibility:** Verified $\gcd(\det(A), 26) = 1$ ($\det(A) = 1$) to ensure a reversible one-to-one mapping over the finite vector space.
* **Matrix Encoding & Gauss-Jordan Inversion:** Transformed plaintext blocks via $C = A \cdot M$ and derived the exact decryption key $A^{-1}$ through elementary row operations ($M = A^{-1} \cdot C$).
* **Spectral Analysis:** Evaluated eigenvalues and eigenvectors ($A\mathbf{v} = \lambda\mathbf{v}$) to identify invariant subspaces under linear transformation.

## Repository Contents
* `report/Hill_Cipher_Matrix_Cryptography_EN.pdf` — Full Technical Report (English).
* `report/Cifrado_Matricial_Hill_Cipher.pdf` — Full Technical Report & Appendices (Spanish).
* `README.es.md` — Project documentation in Spanish.
