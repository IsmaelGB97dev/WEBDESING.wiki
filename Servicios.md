# ESTILO 1
![servicio1](https://github.com/IsmaelGB97dev/WEBDESING/blob/main/secciones/servicios/servicio1.png)

- Con Bootstrap v4: [Descargar](https://github.com/IsmaelGB97dev/WEBDESING/blob/main/secciones/servicios/servicio1.php)

***

# ESTILO 2

~~~

<div>
    <div class="container py-5 services-type1">
        <div class="row">
            <?php for($i=1; $i<=3; $i++): ?>
            <div class="col-lg-4 <?php echo ($i==3)?'col-md-8':'col-md-6';?> col-11 mx-auto">
                <div class="row">
                    <div class="col-11 border ficha m-0 mx-auto my-2">
                        <div class="row">
                            <div class="col-12 p-0">
                                <img src="<?php echo IMG.'/servicios/'. $i .'.jpg'; ?>" alt="Texto alternativo" class="img-fluid w-100">
                            </div>
                        </div>
                        <div class="row bg-secondary cont-info">
                            <div class="col-10 mx-auto mb-3 p-3 info text-center">
                                <h5 class="text-dark">Servicio 1</h5>
                                <p class="text-muted">Lorem ipsum, dolor sit amet consectetur adipisicing elit. Corrupti laborum ...</p>
                                <a href="#" class="t-color1">Read More</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <?php endfor; ?>
        </div>
    </div>
</div>
~~~

~~~
.services-type1 .cont-info {position:relative;}
.services-type1 .info {
    position: relative; bottom: 20px;
    background: rgba( 255, 255, 255, 0.8 );
    box-shadow: 0 8px 32px 0 rgba( 31, 38, 135, 0.37 );
    backdrop-filter: blur( 12.5px );
    -webkit-backdrop-filter: blur( 12.5px );
    border: 1px solid rgba( 255, 255, 255, 0.18 );
}
.services-type1 .ficha {overflow: hidden;}
.services-type1 .ficha img, .services-type1 .ficha .cont-info {transition: 0.3s linear;}
.services-type1 .ficha img{animation: pulse 4s infinite;}
.services-type1 .ficha:hover .cont-info {background-color: var(--color1) !important;}
.services-type1 .ficha:hover .info h5 {color: var(--color1) !important;}
~~~