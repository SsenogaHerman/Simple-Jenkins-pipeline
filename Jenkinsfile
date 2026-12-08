pipeline {
   agent any

   stages{
     
      stage('build'){
            
           steps{  
  		
	echo "executing build stage"
	echo "================================"


	cd ./src/main
        javac App.java


	}


          }

 	stage('test'){
	
	steps {

		echo "Test stage"

}
	}



	stage('deploy'){
	
	steps {
	java App
		}
	
	}





}







}
