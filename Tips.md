### Peticion con header

	  actualizarSolicitudProductoSeccionInformacionCobro(informacionCobro: InformacionCobroModel, idSolicitudProducto: number, token: string, webApiToken) {
		const headers = new Headers({
		  'Authorization': webApiToken
		});
		const auxInformacionProducto = {
		  AuxModeloInformacionCobro: informacionCobro,
		  IdSolicitudProducto: idSolicitudProducto,
		  Token: token
		};
		const options = new RequestOptions({ headers: headers });
		return this._http.post(this.urlActualizarSolicitudProductoSeccionInformacionProducto, auxInformacionProducto, options)
		.map(result => result.json());
	  }

### Ejemplo Rest Get con devolucion de mensaje de error

	[Authorize]
	[HttpGet]
	public IHttpActionResult NombreMetodo(string parametro1, string parametro2)
	{
		try
		{
			return Ok(cliente);
		}
		catch (Exception ex)
		{
			return Content(HttpStatusCode.BadRequest, ex.Message);
		}
	}