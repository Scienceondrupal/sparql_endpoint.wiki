Welcome to the sparql_endpoint wiki!

# Updating data at a SPARQL endpoint

    /**
     * Implements hook_sparql_endpoint_configurations_alter().
     */
    function MYMODULE_sparql_endpoint_configurations_alter(&$config) {
      $config = array(
        'MYMODULE-SPARQL' => array(
          'class' => '\Drupal\sparql_endpoint\SparqlEndpoint',
          'endpoint_url' => 'http://example.com/sparql-auth',
          'response_parser' => '\Drupal\sparql_endpoint\parsers\SparqlEndpointResponseSparqlJsonParser',
          'options' => array(
            // Virtuoso-specific query string parameters.
            'query_string' => array(
              'default-graph-uri' => 'http://data.example.com/',
              'format' => 'application/sparql-results+json',
              'timeout' => '30000',
            ),
          ),
        ),
      );
    }
    
    /**
     * Implements hook_sparql_endpoint_pre_execute_alter().
     */
    function MYMODULE_sparql_endpoint_pre_execute_alter(\Drupal\sparql_endpoint\SparqlEndpointInterface &$endpoint, &$statement, array &$options) {
      // Provide authentication information to an Authenticator w/o having to record it in the database.
      // $options provided in hook_sparql_endpoint_configurations_alter() get written to the Drupal cache.
      // Here, we can lookup the credentials and provide them on-request.
      $options['credentials'] = array(
        'username' => 'my-secret-username',
        'password' => 'my-secret-password',
      );
    }
    
    /**
     * Implements hook_sparql_endpoint_statement_exception().
     */
    function MYMODULE_sparql_endpoint_statement_exception(Exception $e, \Drupal\sparql_endpoint\SparqlEndpointInterface $endpoint, $statement, $options) {
      if ($e instanceof \Drupal\sparql_endpoint\SparqlEndpointException) {
        watchdog('sparql_endpoint', $e->__toString(), array(), WATCHDOG_ERROR);
        drupal_set_message($e->__toString(), 'error');
      }
      else {
        watchdog('sparql_endpoint', $e->getMessage(), array(), WATCHDOG_ERROR);
        drupal_set_message($e->getMessage(), 'error');
      }
    }

### Implementation

    // View the current data.
    $endpoint = sparql_endpoint_get_endpoint('MYMODULE-SPARQL');
    $select = 'SELECT * WHERE { ?s a ?c } LIMIT 10';
    $data = sparql_endpoint_execute_statement($endpoint, $select);
    dpm($data);
    
    // Update the endpoint by clearing all data.
    $clear = 'CLEAR GRAPH <http://adam.bco-dmo.org/>';
    $data = sparql_endpoint_execute_statement($endpoint, $clear);
    dpm($data);
    
    // Select again to ensure data is gone.
    $data = sparql_endpoint_execute_statement($endpoint, $select);
    dpm($data);
