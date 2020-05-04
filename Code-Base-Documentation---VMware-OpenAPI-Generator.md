# Code Base Workflow for VMware OpenAPI Generator

The documentation provides a guide to the working of VMWare Openapi Generator, the workflow execution and explanation of the work performed by each function. Prerequisites for understanding the documentation require being familiar with the structure of [swagger](https://swagger.io/docs/specification/2-0/what-is-swagger/) and [openapi](https://swagger.io/docs/specification/about/) specification files. 

The vmsgen.py is root of the program execution and it contains the main() function. The code is capable of generating openapi specification files from metamodel files by default. In order to generate the swagger 2.0 files, the -oas parameter has to be passed explicitly in the terminal. For better walk through of the code let's try to understand it in parts. 

Also familiarize yourself with the basic directory structure of the repository which goes as follows:
```
vmsgen.py
lib
    common-files
    /api_endpoint
            common-files
            /oas3
            /swagger2
    /rest_endpoint
            common-files
            /oas3
            /swagger2
```
**For generating openapi specification files run:**
```
python3 vmsgen.py -k -vc <vcip> -c -o output 
```
**For generating swagger 2.0 specification files run:**
```
python3 vmsgen.py -k -vc <vcip> -c -o output -oas 2
```

## Part : 1
``` python
def main():
    # Get user input.
    metadata_api_url, rest_navigation_url, output_dir, verify, enable_filtering, GENERATE_METAMODEL, SPECIFICATION, GENERATE_UNIQUE_OP_IDS, TAG_SEPARATOR = connection.get_input_params()
    # Maps enumeration id to enumeration info
    enumeration_dict = {}
    # Maps structure_id to structure_info
    structure_dict = {}
    # Maps service_id to service_info
    service_dict = {}
    # Maps service url to service id
    service_urls_map = {}
```
The ```get_input_params()``` function of the establish_connection.py is used to get the input parameters from the command line. The argument parser object holds all the information required to parse the command line arguments into python objects.

It takes the following parameters as inputs:
1. **metadata-url** : It is the url of the metadata API. If IP address of the vCenter (vcip) is provided, it takes in the values as **https://< vcip >/api**
2. **rest-navigation-url**: This is the url for rest navigation. If vcip is provided this url becomes **https://< vcip >/rest**
3. **vcip**: It is the IP Address of the vCenter server. It is used to specify the metadata-url and rest-navigation-url.
4. **output**: This is output directory where the generated swagger or openapi files will be stored. If the output directory is not supplied, the present working directory is chosen as the output directory.
5. **tag-seperator**: It is the seperator to be used in tag names i.e. '/'.
6. **insecure**: It is used to check the SSL certificate validation. If this parameter is supplied as an input argument, it bypasses the certificate validation. If not passed, the program will check for validation.
7. **unique-operation-ids**: This parameter is passed to generate unique ids for all operation/functions. Default value of this parameter is false. A required semantic rule of the open api specification is that the operations should have a unique operation name even if they are under different paths. If this parameter is ignored the generated swagger file may throw semantic error if it fails the openapi validation.
8. **metamodel-components**: If this parameter is passed, then each metamodel component retreived from the vCenter server is saved in a different .json file under the metamodel directory.
9. **host**: It is the IP Address of the host that serves the API. By default the value is < vcenter >
10. **enable-filtering**: It is used to filter out internal and unrealeased API's so that if service info of the API is still under modification, it is skipped for processing.
11. **oas** : This parameter is used to specify as to which version of swagger file the user wants to generate. By default the generated files are of version 3 i.e openapi. If the user wants to generate the version 2 files, the parameter needs to be passed explicitly.

After processing the input parameters passed by the user, Part 1 declares some dictionary data structures such as enumeration_dict{}, structure_dict{}, service_dict{} and service_urls_map{} which are used to store and process the data retrieved from the metamodel components, services, packages and enumerations.

## Part : 2
``` python
    start = timeit.default_timer()
    print('Trying to connect ' + metadata_api_url)
    session = requests.session()
    session.verify = False
    connector = get_requests_connector(session, url=metadata_api_url)
    if not enable_filtering:
        connector.set_application_context(
            ApplicationContext({SHOW_UNRELEASED_APIS: "True"}))
    print('Connected to ' + metadata_api_url)
    component_svc = connection.get_component_service(connector)
```
The python ```timeit``` library is used to measure the execution of code snippets and it's function ```default_timer()``` fetches the current system time. We use the urllib's connection pooling to create a session object which allows us to persist certain parameters across http requests. The ```get_request_connector()``` is a python automation SDK function to establish connection with the vAPI provider. This function takes in the session object and metadata url as the arguments and returns the connector object. In vCenter, the vAPI provider is a process which converts the vModel specification files to the metamodel and provides them in a format specific to the message protocol which is json here in our case. The vAPI provider is accessed through json RPC and it hits the /api endpoint, hence we require the metadata url. If filtering has been enabled, the ```ApplicationContext``` object is used to filter out the internal and unreleased api's.

``` python
def get_component_service(connector):
    stub_config = StubConfigurationFactory.new_std_configuration(connector)
    component_svc = metamodel_client.Component(stub_config)
    return component_svc
```
In the ```get_component_service()``` function defined inside the lib/utils.py file as above, the stub configuration factory class takes in the connector object in order to create a stub configuration object with all the standard errors registered. This object acts as the configuration data object for the vAPI stub classes. Further, the ```Component()``` method of the ```metamodel_client``` class takes in this stub configuration object to create a ```component_svc``` object which is used to retrive the metamodel information of the component elements. A component is nothing but a set of functionalities deployed and versioned together just like all the libraries that are a part of VMware content library is covered under one component.

## Part : 3
``` python
    dict_processing.populate_dicts(
        component_svc,
        enumeration_dict,
        structure_dict,
        service_dict,
        service_urls_map,
        rest_navigation_url,
        GENERATE_METAMODEL)
    if enable_filtering:
        service_urls_map = dict_processing.get_service_urls_from_rest_navigation(
            rest_navigation_url, verify)

    http_error_map = utils.HttpErrorMap(component_svc)

    package_dict_api, package_dict = dict_processing.add_service_urls_using_metamodel(
        service_urls_map, service_dict, rest_navigation_url)
```

The ```populate_dicts()``` function of the ```lib/dictionary_processing.py``` file fills the data structures that we declared in Part 1. The identifiers of all the component elements present in the component_svc object are listed in the ```components``` list. 

```python
def populate_dicts(
        component_svc,
        enumeration_dict,
        structure_dict,
        service_dict,
        service_urls_map,
        base_url,
        generate_metamodel):
    components = component_svc.list()
    for component in components:
        component_data = component_svc.get(component)
        if generate_metamodel:
            if not os.path.exists('metamodel'):
                os.mkdir('metamodel')
            utils.write_json_data_to_file(
                'metamodel/' + component + '.json',
                objectTodict(component_data))
        component_packages = component_data.info.packages
        for package in component_packages:
            package_info = component_packages.get(package)
            for enumeration, enumeration_info in package_info.enumerations.items():
                enumeration_dict[enumeration] = enumeration_info
            for structure, structure_info in package_info.structures.items():
                structure_dict[structure] = structure_info
                for enum_name, enum_info in structure_info.enumerations.items():
                    enumeration_dict[enum_name] = enum_info
            for service, service_info in package_info.services.items():
                service_dict[service] = service_info
                service_urls_map[get_service_url_from_service_id(
                    base_url, service)] = service
                for structure_name, structure_info in service_info.structures.items():
                    structure_dict[structure_name] = structure_info
                    for et1, et_info1 in structure_info.enumerations.items():
                        enumeration_dict[et1] = et_info1
                for enum_name, enum_info in service_info.enumerations.items():
                    enumeration_dict[enum_name] = enum_info
```

By looping through this list, the ```component_svc.get()``` function retrieves the metamodel information of the component's elements in a ```component_data``` object. Here, if the input parameter **generate_metamodel** is set to True, the metamodel information of each component is written inside a different file in a json format under the metamodel directory. The metamodel information follows a hierarchy structure, consisting of the components at the top. Each component contains metadata of the packages. Each package consists of enumerations, structures and services metadata and a service is further composed of structure and enumeration metadata. This heirarchy structure is followed while iterating the component elements and while filling the dictionaries. The key of each of the dictionaries specifies the name of the element and the value part specifies that element's metamodel information.

```python
def get_service_urls_from_rest_navigation(rest_navigation_url, verify):
    component_services_urls = get_component_services_urls(
        rest_navigation_url, verify)
    return get_all_services_urls(component_services_urls, verify)

def get_component_services_urls(cloudvm_url, verify):
    components_url = utils.get_json(cloudvm_url, verify)['components']['href']
    components = utils.get_json(components_url, verify)
    return [component['services']['href'] for component in components]

def get_all_services_urls(components_urls, verify):
    service_url_dict = {}
    for url in components_urls:
        services = utils.get_json(url, verify)
        for service in services:
            service_url_dict[service['href']] = service['name']
    return service_url_dict
```

The ```service_urls_map``` is populated using the function calls in ```get_service_urls_from_rest_navigation()``` function. This function extracts the urls of the services using the rest navigation url but since these services are inside the components, the url of the component needs to be known first. In order to extract the url of the components, the ```get_component_services_url()``` method is used. It takes in the rest navigation url, makes a request at the /rest endpoint using the requests.get method of the ```get_json()```. This returns a json responses with two main attributes, **components** and **resources**. Each of these attributes, contains a key-value pair where the key is **href** and value contains the **url** from where we can get a list of all the components/resources. An example for components attribute is **[href: https://< vCenter ip >/rest/com/vmware/vapi/rest/navigation/component]** and resources attribute is **[href: https:// < vCenter ip >/rest/com/vmware/vapi/rest/navigation/resources]**. The component url is further used by the ```get_component_services_url()```to extract the urls of all the components inside it. We iterate over these urls one by one to get the list of all the service urls supported by each component url. Finally the ```get_all_services_urls()``` populates the service_urls_map. It gets the service url and fills the dict by putting key as the url link(with base template as **https://< vCenter ip >/rest/com/vmware/< package name >/< service path >**) and value as the service name i.e {link: service_name}.

The ```HttpErrorMap``` class of the ```lib/utils.py``` constructs an error dictionary that maps the vAPI errors corresponding to their HTTP status codes.

```add_service_urls_using_metamodel()``` of the ```lib/dictionary_processing.py``` is used to extract and differentiate the packages which have /api and /rest as their endpoint. The ones with /api as their endpoint are put under the ```package_dict_api{}``` dictionary and ones with /rest are under ```package_dict{}```.
```python
def add_service_urls_using_metamodel(
        service_urls_map,
        service_dict,
        rest_navigation_url):

    package_dict_api = {}
    package_dict = {}

    all_rest_services = []
    for i in service_urls_map:
        all_rest_services.append(service_urls_map[i][0])

    rest_services = {}
    for k, v in service_urls_map.items():
        rest_services.update({
            v: k
        })

    for service in service_dict:
        # if service not in all_rest_services:
        check, path_list = get_paths_inside_metamodel(service, service_dict)
        if check:
            for path in path_list:
                service_urls_map[path] = (service, '/api')
                package_name = path.split('/')[1]
                pack_arr = package_dict_api.get(package_name, [])
                if pack_arr == []:
                    package_dict_api[package_name] = pack_arr
                pack_arr.append(path)
        else:
            service_url = rest_services.get(service, None)
            if service_url is not None:
                service_path = get_service_path_from_service_url(
                    service_url, rest_navigation_url)
                service_urls_map[service_path] = (service, '/rest')
                package = service_path.split('/')[3]
                if package in package_dict:
                    packages = package_dict[package]
                    packages.append(service_path)
                else:
                    package_dict.setdefault(package, [service_path])
            else:
                print("Service doesnot belong to either /api or /rest ", service)
    return package_dict_api, package_dict


def get_paths_inside_metamodel(service, service_dict):
    path_list = set()
    for operation_id in service_dict[service].operations.keys():
        for request in service_dict[service].operations[operation_id].metadata.keys(
        ):
            if request.lower() in ('post', 'put', 'patch', 'get', 'delete'):
                path_list.add(
                    service_dict[service].operations[operation_id].metadata[request].elements['path'].string_value)

    if path_list == set():
        return False, []

    return True, sorted(list(path_list))
```
```add_service_urls_using_metamodel()``` method iterates over the services in ```service_dict{}``` and calls ```get_paths_inside_metamodel()``` to check if the metadata of the service contains http operations like post, put, patch, get and delete. If the service metadata contains these, it's corresponding package name is extracted and used to populate the package_dict_api. So package_dict_api contains keys with package name and value as a list of services urls supported by that package where each entry of the list is a pair of service url and "/api" string. If service metadata does not contain the http operations, the package_dict gets populated with key as package name and value as a list of service urls where each entry of the list is a pair of service url and "/rest" string to signify the endpoint. Hence, these dictionaries look like {package_name: [(service_url, /api)]}

## Part : 4
The rest_endpoint directory contains the ```rest_url_processing.py``` file which provides functionality to process the /rest endpoint specific urls and generate either openapi or swagger files depending upon the user requirement. The ```RestUrlProcessing``` class encapuslates the functions specific to /rest endpoint processing and inherits the ```UrlProcessing``` class defined inside the ```lib/url_processing.py``` which contains functionalities common to /api and /rest endpoints. ```rest_type_handler.py``` takes care of the structure and enumeration type processing for populating the ```type_dict{}``` of the ```process_service_urls()``` and inherits from ```lib/type_handler_common.py``` where type handling features common to /api and /rest have been taken care of. In ```rest_metamodel2spec.py```, functions to get the path and process its http operations for /rest endpoint api's are listed.

```python
    rest = RestUrlProcessing()
    api = ApiUrlProcessing()

    threads = []
    for package, service_urls in six.iteritems(package_dict):
        worker = threading.Thread(
            target=rest.process_service_urls,
            args=(
                package,
                service_urls,
                output_dir,
                structure_dict,
                enumeration_dict,
                service_dict,
                service_urls_map,
                error_map,
                rest_navigation_url,
                enable_filtering,
                SPECIFICATION,
                GENERATE_UNIQUE_OP_IDS))
        worker.daemon = True
        worker.start()
        threads.append(worker)
```
This part makes use of multi-threading to process each **rest endpoint package** independently as a thread and then join these threads together. ```process_service_urls()``` is the entry point function for processing the service urls. It is called by creating an object of ```RestUrlProcessing``` class. Since this function leads to a couple of other major function calls, let's try to get a hold of it in parts. It takes in service_urls of a package for each thread along with couple of other parameters which are processed one by one to deserialize the metadata they contain.
```python
def process_service_urls(
            self,
            package_name,
            service_urls,
            output_dir,
            structure_dict,
            enum_dict,
            service_dict,
            service_url_dict,
            error_map,
            rest_navigation_url,
            enable_filtering,
            spec,
            gen_unique_op_id):
    print('processing package ' + package_name + os.linesep)
    type_dict = {}
    path_list = []
    # PART : 4.1
    for service_url in service_urls:
        service_name, service_end_point = service_url_dict.get(
            service_url, None)
        service_info = service_dict.get(service_name, None)
        if service_info is None:
            continue
        if utils.is_filtered(service_info.metadata, enable_filtering):
            continue
    # PART : 4.1.1
        if self.contains_rm_annotation(service_info):
            for operation in service_info.operations.values():
                url, method = self.find_url_method(operation)
                operation_id = operation.name
                op_metadata = service_info.operations[operation_id].metadata
                if utils.is_filtered(op_metadata, enable_filtering):
                    continue
                operation_info = service_info.operations.get(operation_id)

                if spec == '2':
                    path = swagg.get_path(
                        operation_info,
                        method,
                        url,
                        service_name,
                        type_dict,
                        structure_dict,
                        enum_dict,
                        operation_id,
                        error_map,
                        enable_filtering)
                if spec == '3':
                    path = openapi.get_path(
                        operation_info,
                        method,
                        url,
                        service_name,
                        type_dict,
                        structure_dict,
                        enum_dict,
                        operation_id,
                        error_map,
                        enable_filtering)

                path_list.append(path)
            continue
    # PART : 4.1.2
        service_operations = utils.get_json(
            rest_navigation_url + service_url + '?~method=OPTIONS', False)
        if service_operations is None:
            continue

        for service_operation in service_operations:
            service_name = service_operation['service']
            service_info = service_dict.get(service_name, None)
            if service_info is None:
                continue
            operation_id = service_operation['name']
            if operation_id not in service_info.operations:
                continue
            op_metadata = service_info.operations[operation_id].metadata
            if utils.is_filtered(op_metadata, enable_filtering):
                continue
            url, method = self.find_url(service_operation['links'])
            url = self.get_service_path_from_service_url(
                url, rest_navigation_url)
            operation_info = service_info.operations.get(operation_id)

            if spec == '2':
                path = swagg.get_path(
                    operation_info,
                    method,
                    url,
                    service_name,
                    type_dict,
                    structure_dict,
                    enum_dict,
                    operation_id,
                    error_map,
                    enable_filtering)
            if spec == '3':
                path = openapi.get_path(
                    operation_info,
                    method,
                    url,
                    service_name,
                    type_dict,
                    structure_dict,
                    enum_dict,
                    operation_id,
                    error_map,
                    enable_filtering)

            path_list.append(path)
    # PART : 4.2
    path_dict = self.convert_path_list_to_path_map(path_list)
    # PART : 4.3
    self.cleanup(path_dict=path_dict, type_dict=type_dict)
    if spec == '2':
        rest_swagg_fpp.process_output(
            path_dict,
            type_dict,
            output_dir,
            package_name,
            gen_unique_op_id)
    if spec == '3':
        rest_openapi_fpp.process_output(
            path_dict,
            type_dict,
            output_dir,
            package_name,
            gen_unique_op_id)
```
### Part : 4.1
We start iterating through rest service urls corresponding to each package and get the service name from ```service_urls_map{}``` for each service url. Using the service name, the metamodel information for each service is extracted from ```service_dict{}``` and stored as a ```service_info``` object. A ```service_info``` object contains the following attributes:
```
service_info {
    name:
    operations:
    structures:
    enumerations:
    constants:
    metadata:
    documentation:
    _extra_fields:
    _struct_value:
    _rest_convertor_mode:}
```
If service info object is none or its metadata contains keywords 'changing' or 'proposed', the service info is ignored for processing.
#### Part : 4.1.1
In ```contains_rm_annotations()``` it is checked if the operation's metadata under a service contains request mapping or not i.e. contains details about the method type, the url to request and query paramteres of the operation. If request mapping exists, the ```find_url_method()``` is used to extract the url and methods of the service's operations using operation information parameter. ```get_path()``` is the most important function which takes in operation info and constructs swagger based path specifications. Since path specifications and handling of parameters, responses is a bit different for swagger 2.0 and openapi, two copies of the function are used, one for each specification. For openapi specification handling, ```openapi``` object of ```RestMetamodel2Openapi``` class is constructed and for swagger specification, ```swagg``` object of ```RestMetamodel2Swagger``` is created. 

#### Swagger 2.0 processing:
Here we look into the details of the ```get_path()```. This method takes in the operation info object as one of the parameters and extracts important information from it to build the swagger path specification such as documentation, parameters, errors, output and possible http method. ```find_consumes()``` determines the media type for input parameters in request body i.e. it returns the media type as **application/json** if http method is other than **get** and **delete**.

```python
def get_path(
        self,
        operation_info,
        http_method,
        url,
        service_name,
        type_dict,
        structure_dict,
        enum_dict,
        operation_id,
        error_map,
        enable_filtering):
    documentation = operation_info.documentation
    params = operation_info.params
    errors = operation_info.errors
    output = operation_info.output
    http_method = http_method.lower()
    consumes_json = self.find_consumes(http_method)
    produces = None
    par_array, url = self.handle_request_mapping(url, http_method, service_name,
                                                 operation_id, params, type_dict,
                                                 structure_dict, enum_dict, enable_filtering, rest_swagg_ph)
    response_map = rest_swagg_rh.populate_response_map(
        output,
        errors,
        error_map,
        type_dict,
        structure_dict,
        enum_dict,
        service_name,
        operation_id,
        enable_filtering)

    path_obj = utils.build_path(
        service_name,
        http_method,
        url,
        documentation,
        par_array,
        operation_id=operation_id,
        responses=response_map,
        consumes=consumes_json,
        produces=produces)
    self.post_process_path(path_obj)
    path = utils.add_basic_auth(path_obj)
    return path
```
From here onwards ```get_path()``` makes three important function calls to construct the swagger specification files.
#### Function Call : 1 [handle_request_mapping()]
```handle_request_mapping()``` in ```RestMetamodel2Spec```parent class returns a list of parameter objects specific to http operations. It contains seperate methods to handle the parameters for http operations like put/post/patch, get and delete. Let's go through them one by one.
```python
def process_put_post_patch_request(
        url,
        service_name,
        operation_name,
        params,
        type_dict,
        structure_svc,
        enum_svc,
        enable_filtering,
        object):
    # Path
    path_param_list, other_param_list, new_url = utils.extract_path_parameters(
        params, url)
    par_array = []
    for field_info in path_param_list:
        parx = object.convert_field_info_to_swagger_parameter(
            'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
        par_array.append(parx)

    # Body
    body_param_list = other_param_list

    if body_param_list:
        parx = object.wrap_body_params(
            service_name,
            operation_name,
            body_param_list,
            type_dict,
            structure_svc,
            enum_svc,
            enable_filtering)
        if parx is not None:
            par_array.append(parx)

    return par_array, new_url
```
```process_put_post_patch_request()``` handles the path and body parameters inside the http operations of put, post and patch. It uses ```extract_path_parameters()``` to get a list of field info objects that are path variables and another list of field info objects which are not path variables and also handles the urls that changed due to mismatch of the parameter names.

The field info of path parameters is processed inside ```convert_field_info_to_swagger_parameters()``` which builds swagger parameter objects from metamodel field info objects. In order to achieve this it makes use of the RestTypeHandler class. This class determines the type of the field info object to be either **built-in**, **user-defined** or **generic** and caters to each of them under ```visit_builtin()```, ```visit_user_defined()``` and ```visit_generic()``` respectively.

```visit_builtin()```
1. Handles the native metamodel field info types such as date_time, secret, any_error, dymanic_structure, uri, binary, long, double and id.
2. Converts these API metamodel types to their equivalent swagger types inside ```metamodel_to_swagger_type_converter()```. A second value related to format information is also returned.
3. Constructs the swagger parameter object using the swagger type.

```visit_generic()```
1. Handles the generic metamodel field info types such as **optional**, **list**, **set**, **map** and recursively finds out the metamodel field types under each.
2. For field info type as map, it determines the types for map key and map values separately. The map key type is handled under generic or builtin types whereas map value type is once again recursively handled under builtin, generic or user-defined.
3. Constructs the swagger parameter object using the above types.

```visit_user_defined()```
1. Builds the parameter object using the resource id of user defined type.
2. Checks the user defined resource type to be structure or enumeration using ```check_type()```.

```check_type()```
1. Takes the resource type of user defined type, checks it to be mapping to either structure or enumeration type.
2. For each of these resource types, i.e structure or enumeration, fetches the structure or enumeration info from structure_dict{} and enum_dict{} respectively.
3. Deserializes the structure and enum info to construct a swagger parameter object.

The field info of body parameters is processed inside ```wrap_body_parameters()``` which creates a json wrapper around request body parameters. Parameter names are used as keys and parameter is itself used as the value. The function returns a parameter object with json wrapper around it.

```python
def process_get_request(
        url,
        params,
        type_dict,
        structure_svc,
        enum_svc,
        enable_filtering,
        object):
    param_array = []
    path_param_list, other_params_list, new_url = utils.extract_path_parameters(
        params, url)

    for field_info in path_param_list:
        parameter_obj = object.convert_field_info_to_swagger_parameter(
            'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
        param_array.append(parameter_obj)

    # process query parameters
    for field_info in other_params_list:
        flattened_params = object.flatten_query_param_spec(
            field_info, type_dict, structure_svc, enum_svc, enable_filtering)
        if flattened_params is not None:
            param_array = param_array + flattened_params
    return param_array, new_url
```
```process_get_request()``` also extracts the path and query parameters first. It deals with the field info of path parameters in the same manner as above but uses ```flatten_query_param_spec()``` to take care of the query parameters. The function creates a query parameter for every field info specification. If the field info is simple type i.e string or integer, then it is converted to swagger parameter. The query parameter type is an object but is converted to string as query parameter type object is not supported by swagger 2.0 specification.

```python
def process_delete_request(
        url,
        params,
        type_dict,
        structure_svc,
        enum_svc,
        enable_filtering,
        object):
    path_param_list, other_params, new_url = utils.extract_path_parameters(
        params, url)
    param_array = []
    for field_info in path_param_list:
        parx = object.convert_field_info_to_swagger_parameter(
            'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
        param_array.append(parx)
    for field_info in other_params:
        parx = object.convert_field_info_to_swagger_parameter(
            'query', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
        param_array.append(parx)
    return param_array, new_url
```
```process_delete_request()``` first extracts the path and non - path parameters list just like other http method processing functions have done. Creates parameter objects by using the field info of these lists and by processing the field info type. This method handles both the path and query parameters in a similar manner.

#### Function Call : 2 [populate_response_map()]
```populate_response_map()``` uses the operation info's output object to extract the output object type. It takes care of two types of responses one which lead to a success and others which throw an error in order to populate the ```response_map{}```. It determines the schema of the success response by finding the output object's type using the TypeHandler class. If the schema is not void, a value wrapper for /rest endpoint response is created around the schema along with storing this response wrapper in ```type_dict{}```. For all the request codes that result in an 'ok' message, the success response is added as their value in the ```response_map{}```.

A failed response will be generated if there occurs an error in the execution of an operation. All the errors that can arise while executing an operation are listed in errors object of operation info. We iterate over these errors and get their corresponding response ```status_codes``` from ```error_map{}```. The type of the error is determined using TypeHandler class along with creating a schema object for that error. The ```response_map{}``` for these errors contains its key as the ```status_code``` of the error and value as a ```response_object``` having the documentation and schema for the error.

#### Function Call : 3 [build_path()]
```build_path()``` function inside ```lib/utils.py``` serializes all the data extracted till now from metamodel files to build the path objects for the swagger specification. It takes in the service_name in order to generate tags based on the service names. Tags make it easy to refer to the operations of a resource inside a path. Other input parameters to this function include method type of the path, relative path to an individual endpoint, api documentation, input parameters for the api, api resonse and media types. All this information is wrapped in a path object and returned.

After creating the path object for swagger, ```post_process_path()``` performs some additions and subtractions in the path object. If the path object contains path attribute as ```/com/vmware/cis/session``` and http method as ```post```, a header parameter is added around the parameters attribute of the path object. If the operation id of the path object terminates with **$task**, ```add_query_parameters()``` is executed to add rudimentary support of adding query parameters to the path url. The query parameter ```vm-task=true``` is added as a query parameter at the end of the path url.

As a final step of processing the generated path object, security attribute in the form of Basic Authentication is added to the paths which require it using ```add_basic_auth()``` method. Finally the ```get_path()``` returns a processed path object.

#### OpenAPI 3.0 processing:
```get_path()``` method for oas3.0 takes in the operation info object as one of the parameters and extracts important information from it to build the open api path specification such as documentation, parameters, errors, output and possible http method. Since there is no consumes or produces attribute in open api specification(oas3), ```find_consumes()``` is eliminated here. Also consumes and produces is set to None. The reference path in oas3 specification changes to '#/components/schemas' wherever needed. The three important function calls work the same described in the above specification.
#### Part : 4.1.2
The previous section dealt with processing of service_urls which come with request mapping whereas this section deals with taking care of the older versions of vModel2 files which were designed when /rest endpoints were not in picture. Therefore, a special request mapping is produced in their case by making a get request to service url coupled with rest navigation url and query parameter **METHOD** set to **OPTIONS**. This request if successful returns a list of service operation objects. We iterate through each of these to get the service name and service info. Just as in the above section, we found the url and method for each operation inside the service, here also we do the same but with the ```find_url()``` method. It takes in the list of urls inside a service operation and tries to pick the best url and its corresponding method. The logic for picking the best url is simple. If there is only one url, the job is done. If there are more than one urls then we pick the one that does not contain ~action but contains id: {}. ```get_service_path_from_service_url()``` strips the base url from service url and returns the remaining url. The ```get_path()``` function here remains the same as in 4.1.1 section.

### Part : 4.2
In this part, ```convert_path_list_to_path_map()``` takes in the ```path_list[]``` generated from above sections and converts it into a ```path_dict{}``` dictionary. The structure of the ```path_dict{}``` is {path: {method: pathObject}}. This method helps to combine the paths based on the methods present in them because same path can have multiple methods, e.g. /vCenter/VM can have get, patch, put etc.

### Part : 4.3
```cleanup()``` refines the ```path_list[]``` and ```type_dict{}```. In ```path_list[]``` it deletes the attributes **path** and **method** from the path object. For ```type_dict{}```, if required attribute is present inside properties of the type object, it is removed. The ```process_output()``` is used to serialise the data and create the swagger and openapi object out of it to be written into json files. ```rest_swagg_fpp``` object is created for ```RestSwaggerPathProcessing``` class and ```rest_openapi_fpp``` for ```RestOpenapiPathProcessing``` class to call ```process_output()``` specific to each specification. 

#### Swagger 2.0 processing:
In this section the working of ```process_output()``` is explained after ```path_dict{}``` has been created from path list. This method first performs some preprocessing steps on the path_dict{} and type_dict{} before initializing the final json object for swagger file.

The preprocessing steps are:
1. ```load_description()```: Load the description of swagger file into a dictionary to be added in swagger object.
2. ```remove_com_vmware_from_dict()```: As the name suggests, this method removes the 'com.vmware' from the definition(```type_dict{}```) and paths(```path_dict{}```) and also replaces the '$' with '_' from their keys.
3. ```create_unique_op_ids()```: Takes in ```path_dict{}``` as the input parameter and iterates through all the http operation array. For every operation, it gets the current operation id and calls the ```creates_camelized_op_id()```. It updates the path dictionary with the unique operation id after checking for uniqueness.
4. ```creates_camelized_operation_id()```: Takes the path, http_method and operation dictionary as input parameter. It then iterates through all the operation array to return the current operation id. Appends path to the existing operation id and replaces '/' and '-' with an underscore and removes 'com_vmware_' and splits the remaining string over '_' . Converts the first letter of all the words except the first one from lower to upper. Joins all the words together to returns the new camelcase string.
5. ```remove_query_parameters()```: Swagger specification does not allow to append query parameters to request mapping paths. Hence, this method will move the query parameters from request mapping to parameter section.

A swagger template containing attributes such as swagger specification info, host, security, rest navigation url, path object list(from ```path_dict{}```) and definition(from ```type_dict{}```) is created and written in the output directory in a json format by annotating the file name(package name) with 'rest'.

#### OpenAPI 3.0 processing:
The preprocessing steps remain same as above for oas3. An oas3 template containing attributes such as oas3 specification info, path object list (from ```path_dict{}```) and components/requestBodies (from ```type_dict{}```) is created and written in the output directory in a json format by annotating the file name (package name) with 'rest'. 

## Part : 5
The api_endpoint directory contains the ```api_url_processing.py``` file which provides functionality to process the /api endpoint specific urls and generate either openapi or swagger files depending upon the user requirement. The ```ApiUrlProcessing``` class encapuslates the functions specific to /api endpoint processing and inherits the ```UrlProcessing``` class defined inside the ```lib/url_processing.py``` which contains functionalities common to both /api and /rest endpoints. ```api_type_handler.py``` takes care of the structure and enumeration type processing for populating the ```type_dict{}``` of the ```process_service_urls()``` and inherits from ```lib/type_handler_common.py``` where type handling features common to /api and /rest have been taken care of. In ```api_metamodel2spec.py```, functions to get the path and process its http operations for /api endpoint api's are listed.

```python
    for package, service_urls in six.iteritems(package_dict_api):
        worker = threading.Thread(
            target=api.process_service_urls,
            args=(
                package,
                service_urls,
                output_dir,
                structure_dict,
                enumeration_dict,
                service_dict,
                service_urls_map,
                error_map,
                rest_navigation_url,
                enable_filtering,
                SPECIFICATION,
                GENERATE_UNIQUE_OP_IDS))
        worker.daemon = True
        worker.start()
        threads.append(worker)
    for worker in threads:
        worker.join()
```
This part makes use of multi-threading to process each **api endpoint package** inside ```package_dict_api``` independently as a thread and then join these threads together. ```process_service_urls()``` is the entry point function for processing the api service urls. It is called by creating an object of ```ApiUrlProcessing``` class. Since this function leads to a couple of other major function calls, let's try to get a hold of it in parts. It takes in service_urls of a package for each thread along with couple of other parameters which are processed one by one to deserialise the metadata they contain.

```python
def process_service_urls(
        self,
        package_name,
        service_urls,
        output_dir,
        structure_dict,
        enum_dict,
        service_dict,
        service_url_dict,
        error_map,
        rest_navigation_url,
        enable_filtering,
        spec,
        gen_unique_op_id):
    print('processing package ' + package_name + os.linesep)
    type_dict = {}
    path_list = []
    # PART : 5.1
    for service_url in service_urls:
        service_name, service_end_point = service_url_dict.get(
            service_url, None)
        service_info = service_dict.get(service_name, None)
        if service_info is None:
            continue
        if utils.is_filtered(service_info.metadata, enable_filtering):
            continue
    # PART : 5.1.1
        for operation_id, operation_info in service_info.operations.items():
            method, url = self.api_get_url_and_method(operation_info.metadata)

            # check for query parameters
            if 'params' in operation_info.metadata[method].elements:
                element_value = operation_info.metadata[method].elements['params']
                params = "&".join(element_value.list_value)
                url = url + '?' + params

                if spec == '2':
                    path = swagg.get_path(
                        operation_info,
                        method,
                        url,
                        service_name,
                        type_dict,
                        structure_dict,
                        enum_dict,
                        operation_id,
                        error_map,
                        enable_filtering)
                if spec == '3':
                    path = openapi.get_path(
                        operation_info,
                        method,
                        url,
                        service_name,
                        type_dict,
                        structure_dict,
                        enum_dict,
                        operation_id,
                        error_map,
                        enable_filtering)

                path_list.append(path)
        continue
    # PART : 5.2
    path_dict = self.convert_path_list_to_path_map(path_list)
    # PART : 5.3
    self.cleanup(path_dict=path_dict, type_dict=type_dict)
    if spec == '2':
        api_swagg_fpp.process_output(
            path_dict,
            type_dict,
            output_dir,
            package_name,
            gen_unique_op_id)
    if spec == '3':
        api_openapi_fpp.process_output(
            path_dict,
            type_dict,
            output_dir,
            package_name,
            gen_unique_op_id)
```
### Part : 5.1
We start iterating through api service urls corresponding to each package and get the service name from ```service_urls_dict{}``` for each service url. Using the service name, the metamodel information for each service is extracted from ```service_dict{}``` and stored as a ```service_info``` object. A ```service_info``` object contains the following attributes:
```
service_info {
    name:
    operations:
    structures:
    enumerations:
    constants:
    metadata:
    documentation:
    _extra_fields:
    _struct_value:
    _rest_convertor_mode: }
```
If service info object is none or its metadata contains keywords 'changing' or 'proposed', the service info is ignored for processing and we continue to the next service url.
#### Part : 5.1.1
There are operations present inside a service_info object. We get the ```operation_id``` and ```operation_info``` from the items of a service_info's operations. The operation_info's metadata is checked for presence of http methods like put, post, patch, get and delete by ```api_get_url_and_method()``` which returns the http method and its corresponding url from metadata's elements. Also operation_info's metadata elements are checked for presence of parameters. If parameters are present they are prefixed with an '&' just like query parameters and attached as a suffix at the end of the url.```get_path()``` is the most important function which takes in operation info and constructs swagger based path specifications. Since path specifications and handling of parameters, responses is a bit different for swagger 2.0 and openapi, two copies of the function are used, one for each specification. For openapi specification handling, ```openapi``` object of ```ApiMetamodel2Openapi``` class is constructed and for swagger specification, ```swagg``` object of ```ApiMetamodel2Swagger``` class is created. 

#### Swagger 2.0 processing:
In this section we look into the details of the ```get_path()```. This method takes in the operation info object as one of the parameters and extracts important information from it to build the swagger path specification such as documentation, parameters, errors, output and possible http method. ```find_consumes()``` determines the media type for input parameters in request body i.e. it returns the media type as **application/json** if http method is other than **get** and **delete**.
```python
def get_path(
            self,
            operation_info,
            http_method,
            url,
            service_name,
            type_dict,
            structure_dict,
            enum_dict,
            operation_id,
            error_map,
            enable_filtering):
        documentation = operation_info.documentation
        params = operation_info.params
        errors = operation_info.errors
        output = operation_info.output
        http_method = http_method.lower()
        consumes_json = self.find_consumes(http_method)
        produces = None
        par_array, url = self.handle_request_mapping(url, http_method, service_name,
                                                     operation_id, params, type_dict,
                                                     structure_dict, enum_dict, enable_filtering, api_swagg_ph)
        response_map = api_swagg_rh.populate_response_map(
            output,
            errors,
            error_map,
            type_dict,
            structure_dict,
            enum_dict,
            service_name,
            operation_id,
            enable_filtering)

        path_obj = utils.build_path(
            service_name,
            http_method,
            url,
            documentation,
            par_array,
            operation_id=operation_id,
            responses=response_map,
            consumes=consumes_json,
            produces=produces)
        self.post_process_path(path_obj)
        path = utils.add_basic_auth(path_obj)
        return path
```
From here onwards ```get_path()``` makes three important function calls to construct the swagger specification files.
#### Function Call : 1 [handle_request_mapping()]
```handle_request_mapping()``` in ```ApiMetamodel2Spec```parent class returns a list of parameter objects specific to http operations. It contains seperate methods to handle the parameters for http operations like put/post/patch, get and delete. Let's go through them one by one.
```python
    def process_put_post_patch_request(
            self,
            url,
            service_name,
            operation_name,
            params,
            type_dict,
            structure_svc,
            enum_svc,
            enable_filtering,
            spec):
        """
        Handles http post/put/patch request.
        todo: handle query, formData and header parameters
        """
        # Path
        path_param_list, other_param_list, new_url = utils.extract_path_parameters(
            params, url)
        par_array = []
        for field_info in path_param_list:
            parx = spec.convert_field_info_to_swagger_parameter(
                'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            par_array.append(parx)

        # Body
        body_param_list, other_param_list = utils.extract_body_parameters(
            other_param_list)

        if body_param_list:
            parx = spec.wrap_body_params(
                service_name,
                operation_name,
                body_param_list,
                type_dict,
                structure_svc,
                enum_svc,
                enable_filtering)
            if parx is not None:
                par_array.append(parx)

        # Query
        query_param_list, other_param_list = utils.extract_query_parameters(
            other_param_list)
        for query_param in query_param_list:
            parx = spec.convert_field_info_to_swagger_parameter(
                'query', query_param, type_dict, structure_svc, enum_svc, enable_filtering)
            par_array.append(parx)

        # process query parameters
        for field_info in other_param_list:
            # See documentation of method flatten_query_param_spec to understand
            # handling of all the query parameters; filter as well as non
            # filter
            flattened_params = spec.flatten_query_param_spec(
                field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            if flattened_params is not None:
                par_array = par_array + flattened_params

        return par_array, new_url
```
```process_put_post_patch_request()``` handles the path, body and query parameters inside the http operations of put, post and patch. It uses ```extract_path_parameters()``` to get a list of field info objects that are path variables and another list of field info objects which are not path variables and also handles the urls that changed due to mismatch of the parameter names.

The field info of path parameters is processed inside ```convert_field_info_to_swagger_parameters()``` which builds swagger parameter objects from metamodel field info objects. In order to achieve this it makes use of the ApiTypeHandler class. This class determines the type of the field info object to be either **built-in**, **user-defined** or **generic** and caters to each of them under ```visit_builtin()```, ```visit_user_defined()``` and ```visit_generic()``` respectively.

```visit_builtin()```
1. Handles the native metamodel field info types such as date_time, secret, any_error, dymanic_structure, uri, binary, long, double and id.
2. Converts these API metamodel types to their equivalent swagger types inside ```metamodel_to_swagger_type_converter()```. A second value related to format information is also returned.
3. Constructs the swagger parameter object using the swagger type.

```visit_generic()```
1. Handles the generic metamodel field info types such as **optional**, **list**, **set**, **map** and recursively finds out the metamodel field types under each.
2. For field info type as map, it determines the types for map key and map values separately. The map key type is handled under generic or builtin types whereas map value type is once again recursively handled under builtin, generic or user-defined.
3. Constructs the swagger parameter object using the above types.

```visit_user_defined()```
1. Builds the parameter object using the resource id of user defined type.
2. Checks the user defined resource type to be structure or enumeration using ```check_type()```.

```check_type()```
1. Takes the resource type of user defined type, checks it to be mapping to either structure or enumeration type.
2. For each of these resource types, i.e structure or enumeration, fetches the structure or enumeration info from structure_dict{} and enum_dict{} respectively.
3. Deserializes the structure and enum info to construct a swagger parameter object.

Body and non-body parameters are extracted from non-path parameters using ```extract_body_parameters()```. The field info of body parameters is processed inside ```wrap_body_parameters()``` which creates a json wrapper around request body parameters. Parameter names are used as keys and parameter is itself used as the value. The function returns a parameter object with json wrapper around it.
Query and non - query parameters are extracted from ```extract_query_parameters()```. It uses ```flatten_query_param_spec()``` to take care of the query parameters. The function creates a query parameter for every field info specification. If the field info is simple type i.e string or integer, then it is converted to swagger parameter. The query parameter type is an object but is converted to string as query parameter type object is not supported by swagger 2.0 specification.

```python
  def process_get_request(
            self,
            url,
            params,
            type_dict,
            structure_svc,
            enum_svc,
            enable_filtering,
            spec):
        param_array = []
        path_param_list, other_params_list, new_url = utils.extract_path_parameters(
            params, url)

        for field_info in path_param_list:
            parameter_obj = spec.convert_field_info_to_swagger_parameter(
                'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            param_array.append(parameter_obj)

        query_param_list, other_params_list = utils.extract_query_parameters(
            other_params_list)
        # Query
        for query_param in query_param_list:
            parameter_obj = spec.convert_field_info_to_swagger_parameter(
                'query', query_param, type_dict, structure_svc, enum_svc, enable_filtering)
            param_array.append(parameter_obj)

        # process query parameters
        for field_info in other_params_list:
            # See documentation of method flatten_query_param_spec to understand
            # handling of all the query parameters; filter as well as non
            # filter
            flattened_params = spec.flatten_query_param_spec(
                field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            if flattened_params is not None:
                param_array = param_array + flattened_params
        return param_array, new_url
```
```process_get_request()``` also extracts the path and non-path parameters first. It deals with the field info of path parameters in the same manner as above. It extracts the query and non-query parameters from non-path parameters using ```extract_query_params()``` and the calls ```convert_field_info_to_swagger_parameter()``` to process field info of query parameters. ```flatten_query_param_spec()``` to take care of the non-query parameters. The function creates a query parameter for every field info specification. If the field info is simple type i.e string or integer, then it is converted to swagger parameter. The query parameter type is an object but is converted to string as query parameter type object is not supported by swagger 2.0 specification.

```python
  def process_delete_request(
            self,
            url,
            params,
            type_dict,
            structure_svc,
            enum_svc,
            enable_filtering,
            spec):
        path_param_list, other_params, new_url = utils.extract_path_parameters(
            params, url)
        param_array = []
        for field_info in path_param_list:
            parx = spec.convert_field_info_to_swagger_parameter(
                'path', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            param_array.append(parx)
        for field_info in other_params:
            parx = spec.convert_field_info_to_swagger_parameter(
                'query', field_info, type_dict, structure_svc, enum_svc, enable_filtering)
            param_array.append(parx)
        return param_array, new_url
```
```process_delete_request()``` first extracts the path and non-path parameters list just like other http method processing functions have done. Creates parameter objects by using the field info of these lists and by processing the field info type. This method handles both the path and query parameters in a similar manner.

#### Function Call : 2 [populate_response_map()]
```populate_response_map()``` uses the operation info's output object to extract the output object type. It takes care of two types of responses one which lead to a success and others which throw an error in order to populate the ```response_map{}```. It determines the schema of the success response by finding the output object's type using the ApiTypeHandler class. If the schema is not void, response object is initialized with this schema along with storing this response object in ```type_dict{}```. For all the request codes that result in an 'ok' message, the success response is added as their value in the ```response_map{}```.

A failed response will be generated if there occurs an error in the execution of an operation. All the errors that can arise while executing an operation are listed in errors object of operation info. We iterate over these errors and get their corresponding response ```status_codes``` from ```error_map{}```. The type of the error is determined using check_type() of the ApiTypeHandler class along with creating a ```response_object``` for that error. The ```response_map{}``` for these errors contains its key as the ```status_code``` of the error and value as a ```response_object``` having the documentation and schema for the error.

#### Function Call : 3 [build_path()]
```build_path()``` function inside ```lib/utils.py``` serializes all the data extracted till now from metamodel files to build the path objects for the swagger specification. It takes in the service_name in order to generate tags based on the service names. Tags make it easy to refer to the operations of a resource inside a path. Other input parameters to this function include method type of the path, relative path to an individual endpoint, api documentation, input parameters for the api, api resonse and media types. All this information is wrapped in a path object and returned.

After creating the path object for swagger, ```post_process_path()``` performs some additions and subtractions in the path object. If the path object contains path attribute as ```/com/vmware/cis/session``` and http method as ```post```, a header parameter is added around the parameters attribute of the path object. If the operation id of the path object terminates with **$task**, ```add_query_parameters()``` is executed to add rudimentary support of adding query parameters to the path url. The query parameter ```vm-task =true``` is added as a query parameter at the end of the path url.

As a final step of processing the generated path object, security attribute in the form of Basic Authentication is added to the paths which require it using ```add_basic_auth()``` method. Finally the ```get_path()``` returns a processed path object.

#### OpenAPI 3.0 processing:
```get_path()``` method for oas3.0 takes in the operation info object as one of the parameters and extracts important information from it to build the open api path specification such as documentation, parameters, errors, output and possible http method. Since there is no consumes or produces attribute in open api specification(oas3), ```find_consumes()``` is eliminated here. Also consumes and produces is set to None. The reference path in oas3 specification changes to '#/components/schemas' wherever needed. The three important function calls work the same described in the above specification.

### Part : 5.2
In this part, ```convert_path_list_to_path_map()``` takes in the ```path_list[]``` generated from above sections and converts it into a ```path_dict{}``` dictionary. The structure of the ```path_dict{}``` is {path: {method: pathObject}}. This method helps to combine the paths based on the methods present in them because same path can have multiple methods, e.g. /vCenter/VM can have get, patch, put etc.

### Part : 5.3
```cleanup()``` refines the ```path_list[]``` and ```type_dict{}```. In ```path_list[]``` it deletes the attributes **path** and **method** from the path object. For ```type_dict{}```, if required attribute is present inside properties of the type object, it is removed. The ```process_output()``` is used to serialise the data and create the swagger and openapi object out of it to be written into json files. ```api_swagg_fpp``` object is created for ```ApiSwaggerPathProcessing``` class and ```api_openapi_fpp``` for ```ApiOpenapiPathProcessing``` class to call ```process_output()``` specific to each specification.  

#### Swagger 2.0 processing:
In this section the working of ```process_output()``` is explained after ```path_dict{}``` has been created from path list. This method first performs some preprocessing steps on the path_dict{} and type_dict{} before initializing the final json object for swagger file.

The preprocessing steps are:
1. ```load_description()```: Load the description of swagger file into a dictionary to be added in swagger object.
2. ```remove_com_vmware_from_dict()```: As the name suggests, this method removes the 'com.vmware' from the definition(```type_dict{}```) and paths (```path_dict{}```) and also replaces the '$' with '_' from their keys.
3. ```create_unique_op_ids()```: Takes in ```path_dict{}``` as the input parameter and iterates through all the http operation array. For every operation, it gets the current operation id and calls the ```creates_camelized_op_id()```. It updates the path dictionary with the unique operation id after checking for uniqueness.
4. ```creates_camelized_operation_id()```: Takes the path, http_method and operation dictionary as input parameter. It then iterates through all the operation array to return the current operation id. Appends path to the existing operation id and replaces '/' and '-' with an underscore and removes 'com_vmware_' and splits the remaining string over '_' . Converts the first letter of all the words except the first one from lower to upper. Joins all the words together to returns the new camelcase string.
5. ```remove_query_parameters()```: Swagger specification does not allow to append query parameters to request mapping paths. Hence, this method will move the query parameters from request mapping to parameter section.

A swagger template containing attributes such as swagger specification info, host, security, rest navigation url, path object list(from ```path_dict{}```) and definition(from ```type_dict{}```) is created and written in the output directory in a json format by annotating the file name (package name) with 'api'.

#### OpenAPI 3.0 processing:
The preprocessing steps remain same as above for oas3. An oas3 template containing attributes such as oas3 specification info, path object list (from ```path_dict{}```) and components/requestBodies (from ```type_dict{}```) is created and written in the output directory in a json format by annotating the file name (package name) with 'api'.

## Part : 6
```python
    api_files_list = []
    for name in list(package_dict.keys()):
        api_files_list.append("rest_" + name)

    for name in list(package_dict_api.keys()):
        api_files_list.append("api_" + name)

    api_files = {'files': api_files_list}
    utils.write_json_data_to_file(
        output_dir +
        os.path.sep +
        'api.json',
        api_files)
    stop = timeit.default_timer()
    print('Generated swagger files at ' + output_dir + ' for ' +
          metadata_api_url + ' in ' + str(stop - start) + ' seconds')
```
As package_dict contains the packages of /rest endpoint and package_dict_api contains the packages of /api endpoint, these dictionaries are iterated individually to extract the package names stored in their respective keys which is appended to the api_files_list[]. The content of this list is written in the api.json file as a JSON object. After processing all the packages, the current system time is fetched in the stop variable, subtracted from the start time to get the time in which the swagger file has been generated.
