# Template

Lista de recursos y material

## Libros
## Patologia
[Patologia General, Fausto](https://books.google.com.co/books/content?id=i2o24JW40wAC&printsec=frontcover&img=1&zoom=1&imgtk=AFLRE70L3nmzhdm0w6JL260U0KqI2UBrqv-IFtIfrz_YEddY2i7l5h7sHuXVZ2NYc5tcNfVCOkKN0VHhjfcP1gVXDZZPKzsnvnz_MNJ0LylZVdCqbSfHi5-TWyyBiEobvNabGPlr4v-Z)

## Artículos

### Separacion De Color h&E
A METHOD FOR NORMALIZING HISTOLOGY SLIDES FOR QUANTITATIVE ANALYSIS
Macenko et al.
[Articulo](http://wwwx.cs.unc.edu/~mn/sites/default/files/macenko2009.pdf)
[Código](https://github.com/mitkovetta/staining-normalization)
Desarollados en CIM@LAB
Color separation of H&E stained samples by linearly projecting the RGB representation onto a custom discriminant surface
Dorado et al.
[Articulo](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/10160/101600P/Color-separation-of-HE-stained-samples-by-linearly-projecting-the/10.1117/12.2256966.short)

Blind Colour Separation of H&E Stained Histological Images by Linearly Transforming the Colour Space
Celis et al-
[Articulo](https://onlinelibrary.wiley.com/doi/abs/10.1111/jmi.12304)

# Tutoriales:
## **Algoritmo Detección de Nucleos - Veta Watershed**

Este algoritmo usa algunas reglas para aceptar las regiones candidatas de nucleos (despúes del análisis de cuencas...,) que deben ser ajustados para reducir numero de falsos positivos, falsos negativos, siendo  el primero el más frecuente en este algoritmo.



**'Solidity':** esta definido como la relación: Area/ConvexArea.

**'MassDisplacement':** se definine como la diferencia del centroide de la region y el centroide dezplazado por la región normalizado por el diametro

[[https://www.mathworks.com/help/examples/images/win64/MeasureGrayscaleRegionsExample_03.png|alt=octocat]]

**'BoundarySaliency':**
Se define como la diferencia entre el borde externo e interno de la region bajo analisis.

[[https://github.com/Cimalab-unal/docs/blob/master/digital_pathology/imagenBorde.png|alt=octocat]]


## Visualizar Mascaras de detección de Núcleos:
Una vez se tiene una mascara binaria de la detección se puede dibujar sobre la imágen usando los siguientes comandos de matlab:

**figure;imshow(imoverlay(im,boundarymask(M)),[])**

siendo M las mascara e im la imágen RGB

![Boundaries Nuclei](https://github.com/ykcir/CodesInternship/blob/master/Screenshot%20from%202020-06-16%2014-15-09.png)






# Datasets
100 H&E imageges of colorectal adenocarcinoma, annotated nuclei (epithelial, inflammatory, fibroblast, and miscellaneou):
[WEB](https://warwick.ac.uk/fac/sci/dcs/research/tia/data/crchistolabelednucleihe)

[data](https://warwick.ac.uk/fac/sci/dcs/research/tia/data/crchistolabelednucleihe/crchistophenotypes_2016_04_28.zip)

Annotatted Nuclei from 50 images of 11 patients:

[web](https://zenodo.org/record/1174353#.XSUtRCa21uQ)



MUCIC - Masaryk University Cell Image Collection: 
[web](https://cbia.fi.muni.cz/datasets/)

BreCaHAD: a dataset for breast cancer histopathological annotation and diagnosis:

[web](https://bmcresnotes.biomedcentral.com/articles/10.1186/s13104-019-4121-7)

Dataset of Nuclei from Glioma pathology Whole slides from 2078 images AND lymphocytes  from 1785 images:
[web](https://www3.cs.stonybrook.edu/~cvl/dataset.html)

[Nucleos](http://vision.cs.stonybrook.edu/~lehhou/download/nucleus_classification_dataset.zip)

[Lymphocites](http://vision.cs.stonybrook.edu/~lehhou/home/individual_lym_dataset.zip)
	

# Herramientas para visualizar y anotar Whole Slide Images:
##  Sedeen Viewer (Version gratuita previo registro): 
[web](https://pathcore.com/sedeen/)

}
