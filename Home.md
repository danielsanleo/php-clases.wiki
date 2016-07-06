	# CONSULTA GENERAL
	# ----------------
	public $consulta = 'SELECT nombre,id as Ficha from oficinas';
	
	# Variables Globales
	# ------------------
	//Archivo de configuracion, donde toma los datos para la conexion a la base de datos
	public $ruta_archivo_config = 'config.php';
	public $protocolo='http://';
	public $db;
	
	# MODULOS  EJ: array('2' => 'ficha'); 
	# -----------------------------------
	public $columna=array();
	
	# Animaciones
	public $animacion=array();
	
	# NUEVO REGISTRO
	# --------------
	// Insertar un nuevo registo, si nuevo_registro es 1 se habilita el boton para crearlo
	public $nuevo_registro=0;
	public $url_nuevo;
	public $class_nuevo_registro;
	public $imagen_nuevo ='images/boton-nuevo-operador.png';
		
		//CSS
		public $nuevo_registro_fila_backgroundColor='#F2F2F2';
		
		public $nuevo_registro_td_padding='4px';
		public $nuevo_registro_td_backgroundColor='#BBBBBB';
		
		public $nuevo_registro_imagen_height='28px';
		public $nuevo_registro_imagen_border='0';
	
	# TOTAL REGISTROS
	# ---------------
	// Si es igual a uno, muestra el total de registros encontrados
	public $mostrar_total_registros = 1;
		
		//CSS
		public $total_registros_fila_backgroundColor='#F2F2F2';
		
		public $total_registros_texto_backgroundColor='#F2F2F2';
		public $total_registros_texto_fontFamily="'basic Sans sf', arial, helvetica, sans-serif";
		public $total_registros_texto_padding='5px';
		
		
	# FORM
	# ----
	public $form_name='formulario';
	public $form_id='formulario';
	public $method='POST';
	public $action='#';
	public $enctype='';
	public $form_charset="UTF-8";
	
	# TABLAS
	# ------
	
	// Tabla Primera
	public $tabla_primera_class;
		// CSS
		public $tabla_primera_width='100%';
		
	
	// Tabla Segunda
	public $tabla_segunda_activar = 1;
	public $tabla_segunda_class = 'bordeExterior';
	
		
		// CSS
		public $tabla_segunda_marginBottom='10px';
		public $tabla_segunda_padding='6px';
		public $tabla_segunda_width='100%';
		public $tabla_segunda_textAlign='left';
		public $tabla_segunda_border='0';
		public $tabla_segunda_borderSpacing='0px';
		public $tabla_segunda_borderRadius='10px';
		public $tabla_segunda_backgroundColor='#999999';
		
		public $tabla_segunda_td_backgroundColor='#FFFFFF';
		
		// SubTabla Segunda
			
			//CSS
			public $sub_tabla_segunda_width='100%';
			public $sub_tabla_segunda_padding='6px';
			public $sub_tabla_segunda_border='0';
			public $sub_tabla_segunda_borderSpacing='0';
			
			public $sub_tabla_segunda_td_borderSpacing='0';
			public $sub_tabla_segunda_td_width='5%';
			
			public $sub_tabla_segunda_td_titulo_fontFamily="'basic Sans sf', arial, helvetica,sans-serif";
			
			public $sub_tabla_segunda_img_width='64px';
			public $sub_tabla_segunda_img_border='0';
	
			
	// Tabla Mensaje
		// CSS
		public $tabla_mensaje_texto_padding='5px';
		public $tabla_mensaje_texto_color='#FFFFFF';
		public $tabla_mensaje_texto_fontFamily="'basic Sans sf', arial, helvetica, sans-serif";
		public $tabla_mensaje_texto_border='0';
		public $tabla_mensaje_texto_borderSpacing='0px';
		public $tabla_mensaje_texto_borderRadius='10px';
	
	
	// Tabla Listado
		// CSS
		public $tabla_listado_width='100%';
		public $tabla_listado_backgroundColor='#999999';
		public $tabla_listado_borderSpacing='1px';
		public $tabla_listado_padding='4px';
		public $tabla_listado_textAlign='left';
		public $tabla_listado_marginLeft='auto';
		public $tabla_listado_marginRight='auto';
		public $tabla_listado_fontFamily="'basic Sans sf', arial, helvetica, sans-serif";
		
		
		public $tabla_listado_columna_textAlign='center';
		public $tabla_listado_columna_fontFamily="'basic Sans sf', arial, helvetica, sans-serif";
		
		public $tabla_listado_celda_textAlign='center';
		
			//TR Columnas
			public $td_class_columna='textoBlanco';
			
			//Filas
			public $td_class_fila='texto';
	
	
	
	public $tabla_titulo;
	public $tabla_ruta;
	public $tabla_imagen='images/icono-zonas.png';
		
		
	# MENSAJE INFORMACION
	# -------
	public $tabla_mensaje_class='bordeExterior';
	public $mensaje_imagen='images/icoInfo.png';
	
		// CSS
		public $mensaje_fila_backgroundColor='#FFFFFF';
	
	# --------- #
	#  MÓDULOS  #
	# --------  #
	// FICHA
	public $td_img_ficha;
	public $ruta_ficha;
	
	// IMAGEN 
	public $img_ruta;
	public $img_alt='Imagen';
	public $img_height;
	public $img_width;
	
	public $img_class;
	
	// BUTTON
	public $boton_type='submit';
	public $boton_name='enlace';
	public $boton_value;
	public $boton_texto;
	
	// ELIMINAR
	public $eliminiar=0;
	public $eliminar_imagen = 'images/boton-eliminar.png';
	public $eliminar_tabla='oficinas';
	public $eliminar_columna='id';
	
	// MENSAJE
	public $mensaje_img_ruta="http://www.ader.es/fileadmin/_processed_/b/1/csm_een-servicio-alertas_78dbc1029f.png";
		//CSS
		public $mensaje_img_width='25px';
		public $mensaje_img_height='25px';
	
	
	// SELECT
	// Consulta para traer los campos
	// La segunda Consulta es para saber el total de campos de la tabla 
	// y poder saber cual de ellos se ha elegido
	public $select_consulta;
	public $select_tabla;
	public $select_name = 'seleccionar';
	public $select_texto_defecto = 'Seleccione...';
	public $select_option_value = 'id';
	public $select_option_texto = array();