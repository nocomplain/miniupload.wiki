1. `<input type="file" style="display:none" id="upload" />`
2. `<input type="button" onclick="upload()" />`

3. `<script>`
4. `funtion upload(){`
5. `$("#upload").trigger("click").miniupload({url:"",filetype: ["xls", "xlsx"],data:{param:''}},function(data){`
6. `});`
7. `}`
8. `</script>`