# Gauss’s Law of Electricity

An interactive visualization of Gauss’s law in electric-displacement form. Move a **+4 nC** charge through a spherical Gaussian surface and watch the **net outward flux** and **enclosed free charge** update together.

<img width="1964" height="1260" alt="image" src="https://github.com/user-attachments/assets/b2a9eb7d-e994-41d1-9f99-958416d8ad09" />


## Run locally

Open [index.html](index.html) in a modern browser. The page works offline and contains all of its HTML, CSS, JavaScript, and SVG. It needs no installation, build, or local server.

## Explore the visualization

1. Drag the yellow charge with a mouse or finger. For keyboard control, press **Tab** to focus the charge and use the **arrow keys**.
2. Move the charge around while keeping it fully inside the surface. The field arrows change direction as the charge moves, and both readings stay at **+4 nC**.
3. Drag the charge across the boundary. The dashed arc shows where the Gaussian surface cuts through the charged sphere. Pause partway across to see a value between **0 nC** and **+4 nC**.
4. Move the charge fully outside. A highlighted field line shows an inward crossing **(−)** and an outward crossing **(+)**. Both readings are **0 nC**.

## Physics

$$
\oint_S \mathbf{D}\cdot d\mathbf{A} = \int_V \rho_f\,dV = Q_{\mathrm{free,enc}}
$$

- $S$ is the closed Gaussian surface and $V$ is the volume it encloses.
- $\mathbf{D}$ is electric displacement, measured in $\mathrm{C/m^2}$. The area vector is $d\mathbf{A}=\hat{\mathbf{n}}\,dA$, where $\hat{\mathbf{n}}$ points outward. The dot product selects the signed outward component.
- $\rho_f$ is free-charge density, measured in $\mathrm{C/m^3}$. Both integrals evaluate to a quantity in coulombs.

The diagram is a cross-section of two **three-dimensional spheres**. The smaller sphere has uniform free-charge density and a radius equal to one-fifth of the Gaussian radius. For partial overlap, the app adds the volumes of two spherical caps and multiplies the resulting fraction of the charged sphere by **+4 nC**. The displayed net flux follows from Gauss’s law. The blue arrows illustrate field direction. Their lengths and count are schematic.

| Position of the charged sphere | Enclosed free charge | Net outward flux of D |
| --- | ---: | ---: |
| Fully inside | +4 nC | +4 nC |
| Center on the Gaussian surface | +1.85 nC | +1.85 nC |
| Fully outside | 0 nC | 0 nC |

## Publish with GitHub Pages

1. Put [index.html](index.html) and this README in the repository root and push them to the `main` branch.
2. Open the repository’s **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**. Select `main` and **/ (root)**, then click **Save**.
4. When the deployment finishes, open the site URL shown in the Pages settings.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
