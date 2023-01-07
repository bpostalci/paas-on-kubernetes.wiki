### beautify an HTML source

You need to send a POST request with Content-Type text/plain header parameter and insert an HTML source on the body

#### Request example with curl

    curl --location --request POST ’http://192.168.64.6:30001/beautify’ \  
	--header ’Content-Type: text/plain’ \  
	--data-raw ’<p>berat</p>’

#### Response example

    {  
		"beautifiedHtml": "<!DOCTYPE html PUBLIC \"-//W3C//DTD XHTML 1.0  
		Transitional//EN\"\n\"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd\">  
		xmlns=\"http://www.w3.org/1999/xhtml\">\n <head>\n <title>\n  
		</title>\n </head>\n <body>\n {\"html\":[\"\n <p>\n berat\n </p>\n  
		\"]}\n </body>\n</html>\n\n"  
	}

### check syntax of an HTML source

You need to send a POST request with Content-Type text/plain header parameter and insert a HTML source on the body.

#### Request example with curl

    curl --location --request POST ’http://192.168.64.6:30001/check-syntax’ \  
	--header ’Content-Type: text/plain’ \  
	--data-raw ’<p!>berat</p!>’

#### Response example

    {
		"errors":  "line 1 column 1 - Warning: missing <!DOCTYPE> declaration\nline 1 column 1 -
		 Warning: plain text isn't allowed in <head> elements\nline 1 column 26 - Warning: inserting
		 missing 'title' element\nInputStream: Document content looks like HTML 3.2\n3 warnings, no
		 errors were found!\n"
	}