# Cozum

1. Uygulamayi ac ve `?page=` parametresinin dosya yukleme akisinda kullanildigini dogrula.
2. Filtreyi asmak icin nested traversal payload dene:
   - `?page=....//pages/config`
3. Dosya icerigini dogrudan gormek icin wrapper tabanli payload kullan:
   - `?page=php://filter/convert.base64-encode/resource=pages/config.php`
4. Donen base64 verisini decode et ve sizan kaynak kodu dogrula.
5. Bulguyu impact + reproduction + remediation formatinda raporla.
