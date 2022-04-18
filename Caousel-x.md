~~~
<!-- ================= CAROUSEL ==================== -->
    <div class="carousel" carousel-tiempo="7000">
        <div class="carousel-contenedor">
           <div class="carousel-sliders">
               <div class="carousel-item show">
                   <img src="imagenes/slider/1.png" alt="Negocio x" class="img-fluid" width="1600" height="700">
                   <div class="carousel-texto">
                        <span>Un texto de subencabezado en slider1</span>
                        <h1>Un Encabezado</h1>
                        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quidem, perspiciatis dolore quisquam nesciunt alias repellendus libero natus beatae atque nisi facilis.</p>
                   </div>
               </div>
               <div class="carousel-item">
                    <img src="imagenes/slider/2.png" alt="Negocio x" class="img-fluid" width="1600" height="700">

                    <div class="carousel-texto">
                        <span>Un texto de subencabezado en slider1</span>
                        <h1>Un Encabezado</h1>
                        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quidem, perspiciatis dolore quisquam nesciunt alias repellendus libero natus beatae atque nisi facilis.</p>
                   </div>
                </div>
                <div class="carousel-item">
                    <img src="imagenes/slider/3.png" alt="Negocio x" class="img-fluid" width="1600" height="700">

                    <div class="carousel-texto">
                        <span>Un texto de subencabezado en slider1</span>
                        <h1>Un Encabezado</h1>
                        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quidem, perspiciatis dolore quisquam nesciunt alias repellendus libero natus beatae atque nisi facilis.</p>
                   </div>
                </div>
                <div class="carousel-item">
                    <img src="imagenes/slider/4.png" alt="Negocio x" class="img-fluid" width="1600" height="700">

                    <div class="carousel-texto">
                        <span>Un texto de subencabezado en slider1</span>
                        <h1>Un Encabezado</h1>
                        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Quidem, perspiciatis dolore quisquam nesciunt alias repellendus libero natus beatae atque nisi facilis.</p>
                   </div>
                </div>
           </div>
           <div class="carousel-anterior"><i class="fas fa-arrow-left"></i></div>
           <div class="carousel-siguiente"><i class="fas fa-arrow-right"></i></div>
        </div>
    </div>
~~~

~~~
.carousel-contenedor {
    position: relative;
}
.carousel-contenedor .carousel-sliders {
    overflow: hidden;
}
.carousel .carousel-contenedor .carousel-item {
    display: none;
    position: relative;
}
.carousel .carousel-contenedor .carousel-item.show {
    display: block;
}
.carousel .carousel-item img {
    -webkit-animation: kenburns-bottom 8s ease-out infinite;
        animation: kenburns-bottom 8s ease-out infinite;
    width: 100%;
    max-height: 700px;
    filter: brightness(0.6);
}

@keyframes kenburns-bottom {
    0% {
      -webkit-transform: scale(1) translateY(0);
              transform: scale(1) translateY(0);
      -webkit-transform-origin: 50% 84%;
              transform-origin: 50% 84%;
    }
    100% {
      -webkit-transform: scale(1.25) translateY(15px);
              transform: scale(1.25) translateY(15px);
      -webkit-transform-origin: bottom;
              transform-origin: bottom;
    }
  }
  
  
.carousel .carousel-anterior, .carousel .carousel-siguiente {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    cursor: pointer;
}
.carousel .carousel-siguiente {right: 0px;}
.carousel .carousel-anterior i, .carousel .carousel-siguiente i {
    padding: 0.5em;
    border-radius: 50%;
    font-size: 20px;
    background-color: #000000a6;
    color: #fff;
    margin: auto 0.6em;
}
.carousel .carousel-anterior i:hover, .carousel .carousel-siguiente i:hover {
    background-color: #000;
}

.carousel .carousel-texto {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 60%;
    height: 60%;
    transform: translate(-50%, -50%);
    display: inline-flex;
    flex-direction: column;
    justify-content: center;
}
.carousel .carousel-texto span {
    font-size: 20px;
    font-weight: bold;
    text-transform: uppercase;
    color: #fff;
    animation: slideInRight .4s;
}
.carousel .carousel-texto h1 {
    font-size: 65px;
    color: #fff;
    margin: 0.4em 0em;
    animation: slideInRight .6s;
}
.carousel .carousel-texto p {
    color: #fff;
    line-height: 40px;
    font-size: 18px;
    animation: slideInRight .4s;
}

@media (max-width: 425px) {
    .carousel .carousel-texto { text-align: center;}
    .carousel .carousel-texto span {
        font-size: 1em;
    }
    .carousel .carousel-texto h1 {
        font-size: 2em;
    }
    .carousel .carousel-texto p {
        display: none;
    }
    .carousel .carousel-anterior i, .carousel .carousel-siguiente i {
        font-size: 15px !important;
    }
}

@media (min-width: 426px) and (max-width: 768px) {  
    .carousel .carousel-anterior i, .carousel .carousel-siguiente i {font-size: 16px !important;}
    .carousel .carousel-texto {
        text-align: center;
    }
    .carousel .carousel-texto span {
        font-size: 1.5em;
    }
    .carousel .carousel-texto h1 {
        font-size: 3em;
    }
    .carousel .carousel-texto p { display: none;}
}

@media (min-width: 1024px) {
    .carousel .carousel-texto span {
        font-size: 2.5em;
    }
    .carousel .carousel-texto h1 {
        font-size: 6em;
    }
    .carousel .carousel-texto p {
        font-size: 1.3em;
    }
    .carousel .carousel-anterior i, .carousel .carousel-siguiente i {
        font-size: 1.5em !important;
    }
}
~~~

~~~
// Variables 
const carousel = document.querySelector('.carousel');
const carousel_items = document.querySelectorAll('.carousel-item');
const carousel_anterior = document.querySelector('.carousel-anterior');
const carousel_siguiente = document.querySelector('.carousel-siguiente');
const carousel_tiempo = carousel.getAttribute('carousel-tiempo');
const carousel_items_count = carousel_items.length;
let itemActual = 0;

let carouselTemporizado = () => {
    itemActual++;
    carousel_items.forEach((v, i) => {
        v.classList.remove('show');
    });
    if(itemActual == carousel_items_count) {
        itemActual = 0;
    }
    carousel_items[itemActual].classList.add('show');
};
let intervaloTiempo = setInterval(carouselTemporizado, carousel_tiempo);


// Accion al hacer click en el boton de anterior 
carousel_anterior.addEventListener('click', () => {
    itemActual--;
    carousel_items.forEach((v, i) => {
        v.classList.remove('show');
    });
    if(itemActual == -1) {
        itemActual = carousel_items_count-1;
    }
    carousel_items[itemActual].classList.add('show');
    clearInterval(intervaloTiempo);
    intervaloTiempo = setInterval(carouselTemporizado, carousel_tiempo);
});

carousel_siguiente.addEventListener('click', () => {
    itemActual++;
    carousel_items.forEach((v, i) => {
        v.classList.remove('show');
    });
    console.log(itemActual);
    if(itemActual == carousel_items_count) {
        itemActual = 0;
    } 
    carousel_items[itemActual].classList.add('show');
    clearInterval(intervaloTiempo);
    intervaloTiempo = setInterval(carouselTemporizado, carousel_tiempo);
});
~~~