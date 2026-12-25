Mismo GRBL SERVO de https://github.com/lavolpecheprogramma/grbl-1-1h-servo, pero que al hacer home no baja el lápiz sino que lo mantiene en su posición. 
por defecto al hacer home se desactivaba el spindle (pin donde se conecta el servo), por lo tanto el servo baja el lápiz y raya el papel al hacer home. con esta mofificacion eso no ocurre.

Solo se modificó el archivo limits.c agregando dos lineas debajo de la linea 165:

165 pl_data->condition = (PL_COND_FLAG_SYSTEM_MOTION|PL_COND_FLAG_NO_FEED_OVERRIDE);  // ya existe166
166 pl_data->condition |= gc_state.modal.spindle;     // agregada   
167 pl_data->spindle_speed = gc_state.spindle_speed;  // agregada
