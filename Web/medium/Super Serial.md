Luego de analizar las request y buscar por la web chat gpt me tiro la pista de buscar el robot.txt

Alli vemos un disallow en /admin.phps

Parece ser que en servidores php mal configurados el phps muestra el codigo php.
Por ende podemos ver el codigo fuente de la pagina principal. 
Alli notamos que existe cookie.php y buscandolo en su forma phps veremos su codigo.

Notamos dos funciones particulares
```
if(isset($_COOKIE["login"])){
	try{
		$perm = unserialize(base64_decode(urldecode($_COOKIE["login"])));
		$g = $perm->is_guest();
		$a = $perm->is_admin();
	}
	catch(Error $e){
		die("Deserialization error. ".$perm);
	}
}
```

y que tambien hay otro archivo authentication.php. Alli encontramos tambien
```
class access_log
{
	public $log_file;

	function __construct($lf) {
		$this->log_file = $lf;
	}

	function __toString() {
		return $this->read_log();
	}

	function append_to_log($data) {
		file_put_contents($this->log_file, $data, FILE_APPEND);
	}

	function read_log() {
		return file_get_contents($this->log_file);
	}
}

require_once("cookie.php");
if(isset($perm) && $perm->is_admin()){
	$msg = "Welcome admin";
	$log = new access_log("access.log");
	$log->append_to_log("Logged in at ".date("Y-m-d")."\n");
} else {
	$msg = "Welcome guest";
}
?>
```

Aca tenemos funciones que en base a un error printea algo por pantalla. Si prestamos atencion nosotros podemos modificar justamente ese $perm ya que es una deserializacion de la cookie "login"

