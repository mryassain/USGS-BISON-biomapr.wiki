# Welcome to the USGS-BISON-Biomapr wiki!
`
Welcome to the USGS-BISON-Biomapr wiki!

`<!DOCTYPE html>
<meta charset="utf-8">
<title>Testing</title>

<body>
<select id="select"></select>
<div id="map" style="width:600px;height:600px;margin:0 auto;"></div>
<div id="map2" style="width:600px;height:600px;margin:0 auto;"></div>
<script src="http://ec2-50-17-240-81.compute-1.amazonaws.com/d3.min.js"></script>
<script src="http://ec2-50-17-240-81.compute-1.amazonaws.com/queue.min.js"></script>
<script src="http://ec2-50-17-240-81.compute-1.amazonaws.com/topojson.js"></script>
<script src="http://ec2-50-17-240-81.compute-1.amazonaws.com/biomapr.js"></script>
<script>
biomapr.fill_state_species_select("select","01");
biomapr.blockmap("map","bison_datasource_id","01","Agelaius phoeniceus");
biomapr.blockmap("map2","bison_datasource_id","CT");
</script>
</body>`
[[http://ec2-50-17-240-81.compute-1.amazonaws.com/visualization_v27.html]]

`
[[http://ec2-50-17-240-81.compute-1.amazonaws.com/visualization_v27.html]]
