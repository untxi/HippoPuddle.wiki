<html>
<header>
	<meta charset="utf-8">
</header>

<body>
<div align="center">
	<br>
	<br>
	<img width="500" height="100" src="http://www.cietec.org/wp-content/uploads/2014/07/Firma-TEC-ALTA-RESOLUCION.png">
	<br>
	<br>
	<p>Escuela de Ingeniería en Computación</p><br>
	<br>
	<p>Base de Datos II</p><br>
	<p>Profesor</p>
	<p>Erick Hernández Bonilla</p><br>
	<br>
	<p><b>HippoPuddle</b></p>
	<p>Mini Buscador Web</p>
	<br>
	<br>
	<p>Estudiante</p>
	<p>Samantha Arburola León</p><br>
	<br>
	<br>
	<p>San José, 6 de junio de 2016</p>
</div>
***
<div> 
	<p><b>Explicacion</b></p>
    <br>
    <p><b>Web	Crawler</b><br>
	Una serie de funciones desarrolladas en PHP realizan el siguiente flujo de trabajo:
	<li>
		Tomar un archivo de extención .txt previamente escrito con cierta cantidad de enlaces a sitios web<br>
	</li>
	<li>
		Recorrer cada una de las lineas del archivo<br>
	</li>
	<li>
		Buscar en cada uno de los enlaces los datos de título y texto; el texto sólo será tomado encuenta si se encuentra dentro del tag de párrafo de html (p)<br>
	</li>
	<li>
		Guardar la cantidad de veces que una palabra aparece en un texto<br>
	</li>
	<li>
		En la base de datos; la cual será una instancia de MariaDB, se guardará en la tabla "Palabras":<br>
		<ul>
			<b>+</b>Palabra_ID : haciendo referencia a la llave primaria<br> 
			<b>+</b>Palabra<br> 
			<b>+</b>Cantidad de veces que aparece la palabra en el texto<br>
			<b>+</b>Título: título del sitio web<br>
			<b>+</b>Tag: "p"<br>
			<b>+</b>Enlace<br>
			<b>+</b>TXT_ID: este será el identificador de la línea  donde se guarda el texto en el documento madre<br>
		</ul>		
		El formato para las líneas que se guardaran en el TXT contener de los textos de los enlaces será:<br>
		<p align="center"><b>000000||palabra||enlace||texto</b></p>
	</li>
	<b>***</b> Esto se ejecutará recursivamente hasta un límite de 10 recursiones por enlace<b>***</b>
	</p>
</div>
***
<div> 
	<p><b>Hadoop</b></p><br>
	<li>
		1. Por	cada	palabra	distinta,	¿Cuáles	sitios	web	la	contienen?<br>
	</li>
	<li>2. Para	cada	palabra	distinta en	un	sitio	web,	¿Cuál	es	el	conteo	total	de	la	palabra?
	</li>
	<li>
		3. Para	cada	palabra	distinta en	general,	¿Cuál	es	el	conteo	total	de	la	palabra?
	</li>
	<p>Esta	información	seinserta en una tabla de una	base	de	datos	de	MariaDB</p>
</div>
***
<div> 
	<p><b>Buscador</b></p><br>
	<p>Su función es	hacer	consultas,	estas	se	van	a	devolver dependiendo	de	las	palabras	que	se	busquen,	y	se	ordenan	de	acuerdo	a	la	cantidad	de	veces	que	la palabra	aparezca	en	la	página,	de	acuerdo	con	el	total.</p>
</div>
***
<div> 
	<p><b>Manual de Usuario</b></p>
	<p>Vea el video manual <a href="http://samarburola.wix.com/hippopuddle"><b>AQUÍ<b></a></p>
</div>

</body>
</html>