// Pipeline de la plataforma calculadora-ci (API Flask + PostgreSQL)
pipeline {
  agent any
  triggers {
    // Disparo automatico: revisa GitHub cada 2 minutos y construye si hay commits nuevos
    pollSCM('H/2 * * * *')
  }
  options {
    buildDiscarder(logRotator(numToKeepStr: '20'))
    timeout(time: 15, unit: 'MINUTES')
    disableConcurrentBuilds()
  }
  environment {
    PROYECTO = "calc-jenkins-${env.BUILD_NUMBER}"
  }
  stages {
    stage('Pruebas unitarias') {
      // Contenedor efimero: se crea para esta etapa y se elimina al terminar
      agent { docker { image 'python:3.12-slim'; reuseNode true } }
      steps {
        sh '''
          python -m venv .venv
          . .venv/bin/activate
          pip install --quiet pytest
          mkdir -p reportes
          pytest --junitxml=reportes/pruebas.xml
        '''
      }
      post { always { junit 'reportes/pruebas.xml' } }
    }
    stage('Construir contenedores') {
      steps {
        // La clave de PostgreSQL sale de las credenciales de Jenkins, no del codigo
        withCredentials([string(credentialsId: 'db-password', variable: 'DB_PASS')]) {
          sh 'printf "POSTGRES_DB=calculadora\\nPOSTGRES_USER=calculadora\\nPOSTGRES_PASSWORD=%s\\n" "$DB_PASS" > .env'
        }
        sh 'docker compose -p $PROYECTO build'
        sh 'docker compose -p $PROYECTO up -d --wait'
        sh 'docker compose -p $PROYECTO ps'
      }
    }
    stage('Comunicacion api -> db') {
      steps {
        sh '''
          docker compose -p $PROYECTO exec -T api getent hosts db
          docker compose -p $PROYECTO exec -T api python -c "
import json, time, urllib.request as u
for i in range(20):
    try:
        u.urlopen('http://localhost:5000/salud'); break
    except Exception:
        time.sleep(2)
req = u.Request('http://localhost:5000/operaciones', data=json.dumps({'operacion': 'sumar', 'a': 2, 'b': 3}).encode(), headers={'Content-Type': 'application/json'})
print('Guardar:', u.urlopen(req).read().decode())
datos = json.loads(u.urlopen('http://localhost:5000/operaciones').read())
print('Leer:', datos)
assert any(d['resultado'] == 5.0 for d in datos), 'No se leyo la operacion guardada'
"
        '''
      }
    }
  }
  post {
    always {
      sh 'docker compose -p $PROYECTO down -v || true'
    }
    success { echo "Build ${env.BUILD_NUMBER} OK: los dos contenedores se construyeron y se comunican" }
    failure { echo 'El pipeline fallo: revisa la etapa en rojo' }
  }
}
