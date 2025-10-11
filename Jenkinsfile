pipeline{
    agent any
    stages{
        stage('Preparando Servicios'){
            steps{
                echo 'Preparando Servicios..'
                sh 'docker-compose -p demo down || true'
            }
        }
        stage('Eliminando imagenes antiguas'){
            steps{
                echo 'Eliminando imagenes antiguas..'
                sh '
                IMAGES=$(docker images --filter "label=com.docker.compose.project=demo" -q) || true
                if [ -n "$IMAGES" ]; then
                    docker rmi $IMAGES
                else 
                    echo "No images to remove"
                fi
                '
            }
        }
        //Bajar actualizacion del repositorio
        stage('Descargando actualizacion...'){
            steps{
                checkout scm
            }
        }

        //Construir servicios nuevamente
        stage('Construyendo Servicios...'){
            steps{
                sh 'docker compose up --build -d'
            }
        }
    post{
        always{
            echo 'Pipeline finalizado.'
        }
        success{
            echo 'Pipeline ejecuto con exito.'
        }
        failure{
            echo 'Pipeline fallo.'
        }
    }
}
