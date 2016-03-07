Build a TabFixer.jar and run

`cat filename.ext | java -jar TabFixer.jar > filename.ext.fixed`

TabFixer relies exclusively on open and close brackets to pick the tab level, so it will transform things like this

	whatever whatever whatever {
	something
	 	otherthing
	   yeahThing
	  
	  methodthing() {
	if(true) {
	  lineA
	} else {
		lineB
	}
	if(true) {
	lineC
	}
	else {
	lineD
	}
	  }
	
	  othermethodthing()
	  {
	    line
	  }
	
	thing = {
	thing2: {
	 thing3:"thing"
	}, thing3: {
	
	},
	thing4: {
	
	}
	}
	}

into things like this

	whatever whatever whatever {
	    something
	    otherthing
	    yeahThing
	    
	    methodthing() {
	        if(true) {
	            lineA
	        } else {
	            lineB
	        }
	        if(true) {
	            lineC
	        }
	        else {
	            lineD
	        }
	    }
	    
	    othermethodthing()
	    {
	        line
	    }
	    
	    thing = {
	        thing2: {
	            thing3:"thing"
	        }, thing3: {
	            
	        },
	        thing4: {
	            
	        }
	    }
	}