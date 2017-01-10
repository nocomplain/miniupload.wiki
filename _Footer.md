`<input type="file" style="display:none" id="upload" />`
`<input type="button" onclick="upload()" />`

`<script>`
`funtion upload(){`
`$("#upload").trigger("click").miniupload({url:""},function(data){`
`});`
`}`
`</script>`