# picomd

Un formato markdown semplificato e ridotto all'osso per davvero.
I file hanno estensione ".umd".

Incluso un convertitore umd -> html interpretabile con shell posix.
`picomd-convert example.umd example.html`

Supporta:

- Header dimensione 1-6
  ```
  # h1
  ## h2
  ### h3
  #### h4
  ##### h5
  ###### h6
  ```
- Testo grassetto e italico
  ```
  **grassetto**
  *italico*
  ```
- Link
  ```
  [didascalia](link)
  ```
- Liste non ordinate
   ```
  - punto 1
  - punto 2
  - punto 3
  ```
- Blocchi di codice multi-riga

  ` ``` `

  ` riga 1 `

  ` riga 2 `

  ` ``` `
- Formattazione codice inline
  ```
  `codice inline`
  ```

