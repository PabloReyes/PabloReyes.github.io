---
layout: post
title: Adquisición de Creative Zen Micro
date: '2005-07-23'
published: true
comments: false
image: /images/uploads/posts/adquisicion-de-creative-zen-micro/adquisicion-de-creative-zen-micro.png
excerpt: Mis primeras impresiones del Creative Zen Micro y cómo conseguí pasarle música desde Ubuntu.
archive_source: https://web.archive.org/web/20060522004416/http://tronfi.com:80/2005/07/23/adquisicion-de-creative-zen-micro/
archive_original_urls:
- http://tronfi.com/2005/07/23/adquisicion-de-creative-zen-micro/
archive_original_date: '2005-07-23'
archive_media_changes:
  local_images: 1
---

<p>Despues de pasar el dilema Ipod mini VS. Creative Zen Micro y comparar las características de cada uno, me decidí por el segundo. Ayer precisamente lo compré, en blanco, 180€.</p>
<p>Creí que sería algo mas grande, es un lujazo. Lo que mas me ha sorprendido ha sido el sistema de navegacion. Madre mia, no te manejas pulsando botones, sino poniendo la llema del dedo encima de unas marcas. Si intentas tocarlo con un boli por ejemplo, no funciona. Al principio me pareció un poco complicado, pero al cabo de 15 minutos lo manejas perfectamente.</p>
<p>La primera vez que lo cogí, al intentar bajar a otra cancion por ejemplo, ponía el dedo encima de la marca con una flecha hacia abajo (lo normal) pero no bajaba&#8230; Me empecé a mosquear un poco, pero por casualidad, pasé el dedo desde arriba hacia abajo, como haciendo una linea, y los menus bajaban. Fijaros en esta imagen:</p>

[![Creative Zen Micro blanco, con la zona táctil central entre los controles de reproducción](/images/uploads/posts/archivo-historico/creative-zen-micro.jpg)](https://web.archive.org/web/20060818013439id_/http://tronfi.com/images/zen.jpg)

<p>Como veis, en el centro hay un rectangulo vertical, con dos flechas (hacia arriba y hacia abajo) y un punto en medio. Para bajar de menu/cambiar de cancion/modificar el volumen tienes que poner el dedo en la parte superior del rectangulo e ir bajando sin despegar el dedo. Para hacer &#8216;click&#8217; pones el dedo en medio y ya está. (Espero que se me haya entendido bien)</p>
<p>El tema de la compatibilidad con Linux es regular, aunque no tardé nada ayer en conseguir hacerlo funcionar.</p>
<p>Lo explico:</p>
<!--more-->
<p>Nos vamos a aqui y bajamos gnomad2. Lo instalamos con sudo dpkg -i gnomad2_2.6.3-1_i386.deb</p>
<p>Nos pedirá algunas dependencias, por ejemplo: libnjb4 libc6 libusb</p>
<p>Lo instalamos igual que gnomad2, con sudo dpkg -i nombredelpaquete.deb</p>
<p>Una vez instalado todo esto (comprobad que no os de errores) conectamos nuestro Creative Zen Micro a cualquier puerto USB y abrimos Gnomad2. Si todo ha ido bien, nos lo reconocerá perfectamente y ya podremos pasar datos de nuestro pc al aparatito y viceversa.</p>
<p>Espero que os haya sido de ayuda, si teneis algun problema no dudeis en comentarlo en los comentarios, mandadme un mail o pasarse por el canal de IRC-Hispano #ubuntu</p>
<p>Nos vemos ;)</p>
<p>&#8212;&#8212;&#8212;&#8212;&#8212;&#8212;&#8212;&#8212;&#8212;-<br />
<strong>Edito:</strong><br />
Ahora, en Ubuntu Breezy, basta con hacer <em>sudo aptitude install gnomad2</em>. Lo pillará a la perfección.</p>
