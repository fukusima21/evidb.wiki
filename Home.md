sample

    apply plugin: 'java'

    configurations {
        sqlGenRuntime
    }

    repositories {
        mavenLocal()
        mavenCentral()
    }

    dependencies {
        sqlGenRuntime 'org.netf.evidb:evidb-sqlgen:1.0-SNAPSHOT'
        sqlGenRuntime 'org.postgresql:postgresql:42.0.0'
    }

    task sqlgen << {

        ant.taskdef( resource: 'sqlgentask.properties' , classpath: configurations.sqlGenRuntime.asPath )

        ant.sqlgen( url: 'jdbc:postgresql://localhost:5432/dvdrental'
                , user : 'postgres'
                , password: 'admin'
                , driver    : 'org.postgresql.Driver'
                , dialect : 'postgres'
                , tableTypes : 'TABLE'
                , outputPath : './sqlgen.yml'
                , tableNamePattern             : '.*'
                , ignoredTableNamePattern: ''
        )

    }
