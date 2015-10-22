GET _search
{
   
    query: {
        
        filtered: {
              filter: {
                and: [
                    {term: {"autosalon_id":"1363"}},
                {
                    "range" : {
                        "date" : {
                            "gte": "2015-09-01T00:00:00",
                            "lte": "2015-09-07T00:00:00"
                        }
                    }
                }
                ]
                
                
            }
          
        }
    },
   "aggs" : {
        "click" : {
            "date_histogram" : {
                "field" : "date",
                "interval" : "hour",
                "format" : "yyyy-MM-dd"
            }
        }
    }, 
  

from: 0,
size: 1
}