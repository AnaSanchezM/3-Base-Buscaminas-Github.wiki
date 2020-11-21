Este método sirve para calcular el número de minas que hay, sabiendo que no debemos salirnos del tablero. 
Si en una casilla nos encontramos una mina, sumaremos uno al contador de minas que tenemos.
El valor de i posición vertical de la casilla.
El valor de j posición horizontal de la casilla.
Retornamos el número de minas que hay alrededor de la casilla.
	 */
	private int calculoMinasAdjuntas(int i, int j) {
		int contMinasAlrededor = 0;
		int iInicial = Math.max(0, i - 1); // siempre será -1 para no salirnos del tablero

		int iFinal = Math.min(LADO_TABLERO - 1, i + 1);
		
		int jInicial = Math.max(0, j - 1); // siempre será -1 para no salirnos del tablero

		int jFinal = Math.min(LADO_TABLERO - 1, j + 1);

		for (int vertical = iInicial; vertical <= iFinal; vertical++) {
			for (int horizontal = jInicial; horizontal <= jFinal; horizontal++) {

				if (tablero[vertical][horizontal] == MINA) {
					contMinasAlrededor++;
				}
			}
		}
		return contMinasAlrededor;
	}