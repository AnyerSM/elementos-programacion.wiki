<html>
	<head>
		<title>Usuarios</title>
	</head>
	<body background="Img/Penguins.jpg">
		<br><br><br>
		<center><h1>Interfaz para ingresar nuevo usuario</h1></center>
		
		<form name="nuevo_usuario" method="POST" action="guarda_usuario.php">
			<table align="center">
				<tr>
					<td width="20"><b>Nombre:</b></td>
					<td width="30"><input type="text" name="usuario" size="25" required/></td>
				</tr>
				<tr>
				<td><b>Apellidos:</b></td>
				<td><input type="text" name="apellidos" size="25" required/></td>
				</tr>
				<tr>
				<td><b>Email:</b></td>
				<td><input type="email" name="email" size="25" placeholder="ejemplo@gmail.com" required/></td>
				</tr>
				<tr>
					<td colspan="2"><center><input type="submit" name="enviar" value="Aceptar" /></center></td>
				</tr>
				
			</table>
		</form>
	</body>
</html>