appalter(*args, **kwargs)

Usage: cloud_name, identifier, attribute, value
***
appattach(*args, **kwargs)

Usage: cloud_name, type, load_level = default, load_duration = default, lifetime = none, aidrs = none, pause_step = none, temp_attr_list = empty=empty, async = False
***
appcapture(*args, **kwargs)

Usage: cloud_name, identifier, vmcrs = none, async = False
***
appdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
***
appdrsalter(*args, **kwargs)

Usage: cloud_name, identifier, attribute, value
***
appdrsattach(*args, **kwargs)

Usage: cloud_name, pattern, temp_attr_list = empty=empty, async = False
***
appdrsdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
***
appdrslist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
***
appdrsshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
***
appfail(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
appinit(*args, **kwargs)

Usage: cloud_name, type, load_level = default, load_duration = default, lifetime = none, aidrs = none, pause_step = prepare_provision_complete
*** 
applist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
***
apprepair(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
appresize(*args, **kwargs)

Usage: cloud_name, identifier, role, delta, async = False
***
apprestore(*args, **kwargs)

Usage: cloud_name, identifier, async = False
***
appresume(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
apprun(*args, **kwargs)

Usage: cloud_name, uuid
*** 
apprunstate(*args, **kwargs)

Usage: cloud_name, identifier, runstate, command = unknown, firs = none, async = False
***
appsave(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
appshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
***
appsuspend(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
cldalter(*args, **kwargs)

Usage: cloud_name, object, attribute, value
*** 
cldattach(*args, **kwargs)

Usage: model, name, cloud_definitions = None, temp_attr_list = empty=empty
*** 
cldlist(*args, **kwargs)

Usage: set_default_cloud = false
***
expid(*args, **kwargs)

Usage: cloud_name, command_name
***
firsalter(*args, **kwargs)

Usage: cloud_name, identifier, attribute, value
***
firsattach(*args, **kwargs)

Usage: cloud_name, identifier, scope = , max_simultaenous_faults = , max_total_faults = , ifat = , min_fault_age = , ftl = , temp_attr_list = empty=empty, async = False
***
firsdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
***
firslist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
***
firsshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
***
get_functions(*args, **kwargs)
*** 
get_signature(*args, **kwargs)

Usage: name
*** 
hostfail(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
hostlist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
*** 
hostrepair(*args, **kwargs)

Usage: cloud_name, identifier, async = False
***
hostshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
*** 
monlist(*args, **kwargs)

Usage: cloud_name, object_type
*** 
patternalter(*args, **kwargs)

Usage: cloud_name, pattern_name, attribute, value
*** 
patternlist(*args, **kwargs)

Usage: cloud_name
*** 
patternshow(*args, **kwargs)

Usage: cloud_name, pattern
*** 
poollist(*args, **kwargs)

Usage: cloud_name
*** 
reset_refresh(*args, **kwargs)

Usage: cloud_name
*** 
rolealter(*args, **kwargs)

Usage: cloud_name, role_name, attribute, value
*** 
rolelist(*args, **kwargs)

Usage: cloud_name
*** 
roleshow(*args, **kwargs)

Usage: cloud_name, role
*** 
should_refresh(*args, **kwargs)

Usage: cloud_name
*** 
statealter(*args, **kwargs)

Usage: cloud_name, identifier, new_state
***
stateshow(*args, **kwargs)

Usage: cloud_name, state = 
*** 
stats(*args, **kwargs)

Usage: cloud_name
***  
typealter(*args, **kwargs)

Usage: cloud_name, type_name, attribute, value
*** 
typelist(*args, **kwargs)

Usage: cloud_name
*** 
typeshow(*args, **kwargs)

Usage: cloud_name, vapp_type
*** 
viewlist(*args, **kwargs)

Usage: cloud_name
*** 
viewshow(*args, **kwargs)

Usage: cloud_name, object, criterion, expression, sorting = default, filter = default
*** 
vmalter(*args, **kwargs)

Usage: cloud_name, identifier, attribute, value
*** 
vmcapture(*args, **kwargs)

Usage: cloud_name, identifier, vmcrs = none, async = False
*** 
vmcattach(*args, **kwargs)

Usage: cloud_name, identifier, temp_attr_list = empty=empty, async = False
***  
vmcdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
*** 
vmcrsattach(*args, **kwargs)

Usage: cloud_name, identifier, scope = , max_simultaneous_cap_reqs = , max_total_cap_reqs = , ivmcat = , min_cap_age = , temp_attr_list = empty=empty, async = False
***
vmcrsdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
*** 
vmcrslist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
*** 
vmcrsshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
*** 
vmcshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
*** 
vmdetach(*args, **kwargs)

Usage: cloud_name, identifier, force = False, async = False
*** 
vmfail(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
*** 
vminit(*args, **kwargs)

Usage: cloud_name, role, vmc_pool = auto, size = default, pause_step = prepare_provision_complete
*** 
vmlist(*args, **kwargs)

Usage: cloud_name, state = default, limit = none
***
vmrepair(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
*** 
vmresize(*args, **kwargs)

Usage: cloud_name, identifier, resource, value
***
vmresume(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
vmrun(*args, **kwargs)

Usage: cloud_name, uuid
***
vmrunstate(*args, **kwargs)

Usage: cloud_name, identifier, runstate, command = unknown, firs = none, async = False
*** 
vmsave(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
*** 
vmshow(*args, **kwargs)

Usage: cloud_name, identifier, key = all
*** 
vmsuspend(*args, **kwargs)

Usage: cloud_name, identifier, firs = none, async = False
***
waitfor(*args, **kwargs)

Usage: cloud_name, time, update_interval = default
***