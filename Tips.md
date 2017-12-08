### Peticion con herder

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