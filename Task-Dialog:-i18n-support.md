### i18n support

Common text in the dialog can be shown in any language by putting locale specific resource bundle named `task-dialog_<locale_id>.properties` on the classpath and switching default locale. 
The library has following built-in bundles under ’src/main/resources’:

<table>
  <tr><th>Bundle</th><th>Locale</th></tr>
  <tr><td>Default</td><td>en</td></tr>
  <tr><td>Spanish</td><td>es</td></tr>
  <tr><td>French</td><td>fr</td></tr>
  <tr><td>Italian</td><td>it</td></tr>
  <tr><td>German</td><td>de</td></tr>
  <tr><td>Polish</td><td>pl</td></tr>
  <tr><td>Chinese</td><td>cn</td></tr>
  <tr><td>Portuguese</td><td>pt_PT</td></tr>
  <tr><td>Brazilian</td><td>pt_BR</td></tr>
</table>  
More info about on Java i18n support can be found at http://java.sun.com/docs/books/tutorial/i18n/resbundle/propfile.html