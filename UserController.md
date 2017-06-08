# UserController

> `public function show($id)`
>
> param $id Integer UserID
>
> Gibt das Dashboard-view für den übergebenen Benutzer zurück.



> `public function edit($id)`
>
> param $id Integer UserID
>
> Gibt das Editformular-View für den übergebenen Benutzer zurück.



> `public function update(Request $request)`
>
> Aktualisiert den in `$request` übergebenen Benutzer.



> `public function destroy($id)`
>
> param $id Integer UserID
>
> Entfernt den übergebenen Benutzer.



> `public function storeUpload(Request $request)`
>
> Speichert das übergebene Benutzerbild und aktualisiert den Angemeldeten Benutzer.