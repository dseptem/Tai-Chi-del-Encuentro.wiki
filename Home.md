Welcome to the Tai-Chi-del-Encuentro wiki!

THEME BASE:

company theme de bootstrap w3school

**-facilitar lectura de texto sobre fondos brillantes/coloridos**

solucionado con css "whitesmoke", agrega un layer de fondo blanco con opacidad reducida sobre el background
PLUS border-radius a la columna para que quede estético

background: rgba(255,255,255,0.4);
border-radius:25px;

**-carousel desalineado en chrome**

solucionado con style:

overflow: hidden; z-index: 1000

**mover botones y caption del carousel**

agregar "bottom: -/+ *px;" al style

**-script de proteccion para email**

<script type="text/javascript">
<!-- 
    // protected email script by Joe Maller
    // JavaScripts available at http://www.joemaller.com
    // this script is free to use and distribute
    // but please credit me and/or link to my site

    emailE = 'taichidelencuentro.com.ar'
    emailE = ('info' + '@' + emailE)
    document.write('<A href="mailto:' + emailE + '">' + emailE + '</a>')

    //-->
                            </script>

<noscript>
              <em>Email address protected by JavaScript.<br>
              Please enable JavaScript to contact me.</em>
</noscript>

**-columnas centradas/movidas**

solucionado con col-**-offset-*

**-custom fonts**

un font-face por cada font

@font-face {
    font-family:'Matura MT Script Capitals';
    src: url('/assets/Maturasc.ttf');
}

**-mini scrollbar horizontal en mobile**

solucionado con css: 

html {
    overflow-x: hidden;
}

**-background roto en mobile:**

solucionado creando dos wallpaper (uno desktop y uno mobile) y luego css:

@media only screen and (max-width: 767px) {
    .megabg {
        /*background-color:#f6eebf*/
        background: url(bamboo-smoked-xs.jpg) no-repeat center center fixed;
        position:fixed;
        width: 100%;
        height: 100%;
        top: 0;
        left: 0;
        z-index: 0;
        -webkit-background-size: cover;
        -moz-background-size: cover;
        -o-background-size: cover;
        background-size: cover;
        overflow: scroll;
        -webkit-overflow-scrolling: touch;
        overflow-x:hidden;
    }
}

**-font antialiased (no funciona en desktop del todo? pero en mobile si) :**

-moz-osx-font-smoothing: grayscale !important;
text-rendering: optimizeLegibility !important;
-webkit-font-smoothing: antialiased !important;

**carousel modal roto en chrome:**    
moviendo el div del modal al final del documento