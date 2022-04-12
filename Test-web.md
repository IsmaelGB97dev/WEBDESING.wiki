~~~
<div class="container-fluid bg-light py-5">
        <div class="container">
            <div class="row py-5">
                <div class="col-12 text-center text-success">
                    <h1 class="head-back border">
                        <p>Services</p>
                        Un texto de encabezado principal
                    </h1>
                </div>
            </div>
        </div>
    </div>

    <div class="container-xxl section1 py-0 py-md-3">
        <div class="row">
            <div class="col-lg-6 col-md-8 bg-dark text-white cont-text">
                <h1 class="h2">Un encabezado</h1>
                <p>Nam euismod porttitor tortor eu tempus. Proin sollicitudin ultricies dui eget porta. Proin faucibus metus eros, ut euismod magna luctus ac. Pellentesque ex lacus, faucibus sed ipsum eu, sagittis condimentum leo. Aliquam semper auctor sem, eu tincidunt est consectetur et. Nulla facilisi. Sed risus odio, malesuada et eros id, placerat egestas arcu. Phasellus et rhoncus leo, at dignissim ipsum. Phasellus porttitor tortor a bibendum aliquet. Vestibulum porttitor pharetra tellus et posuere. Maecenas nec lorem diam. Nullam blandit lacus in lectus aliquam ullamcorper vel nec nisi. Fusce id justo ipsum.</p>
                <a href="#" class="btn btn-lg bg-success text-white">Call to action</a>
            </div>
            <div class="col-12 d-block d-md-none p-0">
                <img src="imagenes/foto1.png" alt="Foto" loading="lazy" class="img-fluid">
            </div>
        </div>
    </div>
    
    <div class="container-fluid bg-secondary py-5">
        <div class="row py-5">
            <div class="col-12 text-center text-white">
                <h1>Aqui esta una seccion x</h1>
            </div>
        </div>
    </div>
~~~

***
~~~
.section1 {
    background: url(imagenes/foto1.png) no-repeat;
    background-size: 60% 100% ;
    background-position: center right;
}


.cont-text {
    padding: 3em 4em;
    position: relative;
    bottom: 2em;
    border: 1px solid #fff;
}

@media (max-width: 576px) {
    .section1 {
        background-image: none;
    }
    .cont-text {
        text-align: center;
        padding: 2em 1.5em;
        bottom: 0px;
    }
}
@media (min-width: 576px) and (max-width: 768px) {
    .section1 {
        background-size: 90% 100%;   
    }
} 

@media (min-width: 1200px) {
    .section1 {
        background-size:60% auto;
        /* max-width: 1200px; */
    }
}

.head-back { position: relative;}
.head-back p {
    text-transform: uppercase;
    -webkit-text-stroke: 1px #000;
    color: transparent;
    font-size: 3em;
    opacity: 0.3;
    position: absolute;
    top: -90px;
    left: 100px;
}

~~~