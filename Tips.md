### Acceso a atributos html

    [attr.nombre-atributo]="value"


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

### forkJoin Observables Paralelos Y eventos Finales

         import { forkJoin } from 'rxjs/observable/forkJoin';
         import 'rxjs/add/operator/finally';

	 cargarCatalogos(): Observable<void> {
		return new Observable(observer => {
		  const usuario = this._authService.obtenerUsuarioLogeado();
		  this.blockUISeccionInformacionProducto.start('Loading...');
		  forkJoin(
			this._productoService.obtenerCatalogoProductoCombo(usuario.Token, usuario.WebApiToken),
			this._detalleCatalogoService.obtenerListadoDetalleCatalogoCombo('TPOCNV', usuario.Token, usuario.WebApiToken),
			this._detalleCatalogoService.obtenerListadoDetalleCatalogoCombo('TPOPRD', usuario.Token, usuario.WebApiToken),
			this._detalleCatalogoService.obtenerListadoDetalleCatalogoCombo('LNANEG', usuario.Token, usuario.WebApiToken),
			this._detalleCatalogoService.obtenerListadoDetalleCatalogoCombo('SGMNEG', usuario.Token, usuario.WebApiToken),
			this._detalleCatalogoService.obtenerListadoDetalleCatalogoCombo('ORGNEG', usuario.Token, usuario.WebApiToken),
			this._sponsorService.obtenerListadoSponsorCombo(true, usuario.Token, usuario.WebApiToken)
		  ).finally(() => this.blockUISeccionInformacionProducto.stop()).subscribe(result => {
			this.listaProductoAnterior = this.formularioInformacionProducto.controls['IdProductoAnterior'].valueChanges
			  .pipe(
			  startWith({} as any),
			  map(x => x && typeof x === 'object' ? x.Nombre : x),
			  map(filter => filter ? this.filterByNombre(filter, result[0]) : result[0].slice())
			);
			this.listaTipoConvenio = result[1];
			this.listaTipoProducto = result[2];
			this.listaLineaNegocio = result[3];
			this.listaSegmentoNegocio = result[4];
			this.listaOrigenNegocio = result[5];
			this.listaSponsor = result[6];
			observer.next();
			observer.complete();
		  });
		});
	  }

### Guards

    @Injectable()
    export class AuthGuardService implements CanActivate {
      private usuario: UsuarioModel;
      constructor(  ) { }
      canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) {
        // Validacion del Login
        if (sessionStorage.getItem('Usuario')) {
          this.usuario = JSON.parse(sessionStorage.getItem('Usuario'));
          if (this.usuario.EstadoLogin) {
            return true;
          }
        }
        console.error('Blokeado por el GUARD');
        return false;
      }
    }