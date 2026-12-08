pipeline {
   agent any

   stages{
     
      stage('build'){
            
           steps{  
  		
	echo "executing build stage"
	echo "================================"

       sh '''
       
	cd ./src/main
        javac App.java
        '''

	}


          }

 	stage('test'){
	
	steps {

		echo "Test stage"

}
	}



	stage('deploy'){
	
	steps {
	

      
	sh '''
        cd ./src/main
	java App
	'''
		}
	
	}





}







}
