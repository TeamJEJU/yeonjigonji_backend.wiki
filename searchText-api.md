# searchText

default 주소 : https://localhost

|메소드|경로|설명|
|------|---|---|
|POST| /item/result|텍스트 검색|

## Request Body
{   
   "searchBy" : "itemNm",     
   "searchQuery" : "삐아"    
}

## Response

### Success
{   
"content" : [  
{   
"id" : 12,   
"brandN," : "삐아",  
"untNm" : 삐아 네버다이 틴트 - 01실속파",  
"color" : "C24E58",  
"price" : 7000,  
"similarity" : null,  
"repImg" : "/images/prdimg/20201116/10006393/10006393_D_001_360.jpg"  
},   
{  
"id" : 13,  
"brandN," : "삐아",  
"untNm" : 삐아 네버다이 틴트 - 02의리파",  
"color" : "CC4D3F",  
"price" : 7000,  
"similarity" : null,  
"repImg" : "/images/prdimg/20201116/10006393/10006393_D_001_360.jpg"  
}  
]  
}  