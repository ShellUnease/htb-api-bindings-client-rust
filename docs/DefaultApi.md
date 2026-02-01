# \DefaultApi

All URIs are relative to *https://labs.hackthebox.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**v4_access_ovpnfile_id_id1_get**](DefaultApi.md#v4_access_ovpnfile_id_id1_get) | **GET** /v4/access/ovpnfile/{id}/{id1} | GET ovpnfile by id
[**v4_access_ovpnfile_id_id1_id2_get**](DefaultApi.md#v4_access_ovpnfile_id_id1_id2_get) | **GET** /v4/access/ovpnfile/{id}/{id1}/{id2} | GET ovpnfile by id
[**v4_challenge_categories_list_get**](DefaultApi.md#v4_challenge_categories_list_get) | **GET** /v4/challenge/categories/list | GET list
[**v4_challenge_download_id_get**](DefaultApi.md#v4_challenge_download_id_get) | **GET** /v4/challenge/download/{id} | GET download by id
[**v4_challenge_id_writeup_get**](DefaultApi.md#v4_challenge_id_writeup_get) | **GET** /v4/challenge/{id}/writeup | GET writeup by id
[**v4_challenge_info_id_get**](DefaultApi.md#v4_challenge_info_id_get) | **GET** /v4/challenge/info/{id} | GET info by id
[**v4_challenge_own_post**](DefaultApi.md#v4_challenge_own_post) | **POST** /v4/challenge/own | POST own
[**v4_challenge_recommended_get**](DefaultApi.md#v4_challenge_recommended_get) | **GET** /v4/challenge/recommended | GET recommended
[**v4_challenges_get**](DefaultApi.md#v4_challenges_get) | **GET** /v4/challenges | GET challenges
[**v4_challenges_id_download_link_get**](DefaultApi.md#v4_challenges_id_download_link_get) | **GET** /v4/challenges/{id}/download_link | GET download_link by id
[**v4_connection_status_get**](DefaultApi.md#v4_connection_status_get) | **GET** /v4/connection/status | GET status
[**v4_connections_servers_get**](DefaultApi.md#v4_connections_servers_get) | **GET** /v4/connections/servers | GET servers
[**v4_connections_servers_switch_id_post**](DefaultApi.md#v4_connections_servers_switch_id_post) | **POST** /v4/connections/servers/switch/{id} | POST switch by id
[**v4_container_start_post**](DefaultApi.md#v4_container_start_post) | **POST** /v4/container/start | POST start
[**v4_container_stop_post**](DefaultApi.md#v4_container_stop_post) | **POST** /v4/container/stop | POST stop
[**v4_home_banners_get**](DefaultApi.md#v4_home_banners_get) | **GET** /v4/home/banners | GET banners
[**v4_machine_active_get**](DefaultApi.md#v4_machine_active_get) | **GET** /v4/machine/active | GET active
[**v4_machine_graph_matrix_id_get**](DefaultApi.md#v4_machine_graph_matrix_id_get) | **GET** /v4/machine/graph/matrix/{id} | GET matrix by id
[**v4_machine_profile_id_get**](DefaultApi.md#v4_machine_profile_id_get) | **GET** /v4/machine/profile/{id} | GET profile by id
[**v4_machine_recommended_get**](DefaultApi.md#v4_machine_recommended_get) | **GET** /v4/machine/recommended | GET recommended
[**v4_machine_walkthroughs_id_get**](DefaultApi.md#v4_machine_walkthroughs_id_get) | **GET** /v4/machine/walkthroughs/{id} | GET walkthroughs by id
[**v4_machine_walkthroughs_language_list_get**](DefaultApi.md#v4_machine_walkthroughs_language_list_get) | **GET** /v4/machine/walkthroughs/language/list | GET list
[**v4_machines_id_adventure_get**](DefaultApi.md#v4_machines_id_adventure_get) | **GET** /v4/machines/{id}/adventure | GET adventure by id
[**v4_machines_id_tasks_get**](DefaultApi.md#v4_machines_id_tasks_get) | **GET** /v4/machines/{id}/tasks | GET tasks by id
[**v4_navigation_main_get**](DefaultApi.md#v4_navigation_main_get) | **GET** /v4/navigation/main | GET main
[**v4_notices_get**](DefaultApi.md#v4_notices_get) | **GET** /v4/notices | GET notices
[**v4_prolab_certificates_get**](DefaultApi.md#v4_prolab_certificates_get) | **GET** /v4/prolab/certificates | GET certificates
[**v4_prolab_id_changelogs_get**](DefaultApi.md#v4_prolab_id_changelogs_get) | **GET** /v4/prolab/{id}/changelogs | GET changelogs by id
[**v4_prolab_id_faq_get**](DefaultApi.md#v4_prolab_id_faq_get) | **GET** /v4/prolab/{id}/faq | GET faq by id
[**v4_prolab_id_flags_get**](DefaultApi.md#v4_prolab_id_flags_get) | **GET** /v4/prolab/{id}/flags | GET flags by id
[**v4_prolab_id_info_get**](DefaultApi.md#v4_prolab_id_info_get) | **GET** /v4/prolab/{id}/info | GET info by id
[**v4_prolab_id_machines_get**](DefaultApi.md#v4_prolab_id_machines_get) | **GET** /v4/prolab/{id}/machines | GET machines by id
[**v4_prolab_id_overview_get**](DefaultApi.md#v4_prolab_id_overview_get) | **GET** /v4/prolab/{id}/overview | GET overview by id
[**v4_prolab_id_progress_get**](DefaultApi.md#v4_prolab_id_progress_get) | **GET** /v4/prolab/{id}/progress | GET progress by id
[**v4_prolab_id_reviews_overview_get**](DefaultApi.md#v4_prolab_id_reviews_overview_get) | **GET** /v4/prolab/{id}/reviews_overview | GET reviews_overview by id
[**v4_prolab_id_subscription_get**](DefaultApi.md#v4_prolab_id_subscription_get) | **GET** /v4/prolab/{id}/subscription | GET subscription by id
[**v4_prolabs_get**](DefaultApi.md#v4_prolabs_get) | **GET** /v4/prolabs | GET prolabs
[**v4_pwnbox_status_get**](DefaultApi.md#v4_pwnbox_status_get) | **GET** /v4/pwnbox/status | GET status
[**v4_pwnbox_usage_get**](DefaultApi.md#v4_pwnbox_usage_get) | **GET** /v4/pwnbox/usage | GET usage
[**v4_season_list_get**](DefaultApi.md#v4_season_list_get) | **GET** /v4/season/list | GET list
[**v4_season_user_rank_id_get**](DefaultApi.md#v4_season_user_rank_id_get) | **GET** /v4/season/user/rank/{id} | GET rank by id
[**v4_sherlocks_categories_list_get**](DefaultApi.md#v4_sherlocks_categories_list_get) | **GET** /v4/sherlocks/categories/list | GET list
[**v4_sherlocks_get**](DefaultApi.md#v4_sherlocks_get) | **GET** /v4/sherlocks | GET sherlocks
[**v4_sherlocks_id_play_get**](DefaultApi.md#v4_sherlocks_id_play_get) | **GET** /v4/sherlocks/{id}/play | GET play by id
[**v4_sherlocks_id_progress_get**](DefaultApi.md#v4_sherlocks_id_progress_get) | **GET** /v4/sherlocks/{id}/progress | GET progress by id
[**v4_sherlocks_id_tasks_get**](DefaultApi.md#v4_sherlocks_id_tasks_get) | **GET** /v4/sherlocks/{id}/tasks | GET tasks by id
[**v4_sherlocks_id_tasks_id1_flag_post**](DefaultApi.md#v4_sherlocks_id_tasks_id1_flag_post) | **POST** /v4/sherlocks/{id}/tasks/{id1}/flag | POST flag by id
[**v4_sherlocks_id_writeup_get**](DefaultApi.md#v4_sherlocks_id_writeup_get) | **GET** /v4/sherlocks/{id}/writeup | GET writeup by id
[**v4_sherlocks_name_get**](DefaultApi.md#v4_sherlocks_name_get) | **GET** /v4/sherlocks/{name} | GET sherlocks by name
[**v4_user_anonymized_id_get**](DefaultApi.md#v4_user_anonymized_id_get) | **GET** /v4/user/anonymized/id | GET id
[**v4_user_apptoken_create_post**](DefaultApi.md#v4_user_apptoken_create_post) | **POST** /v4/user/apptoken/create | POST apptoken create
[**v4_user_apptoken_list_get**](DefaultApi.md#v4_user_apptoken_list_get) | **GET** /v4/user/apptoken/list | GET list
[**v4_user_info_get**](DefaultApi.md#v4_user_info_get) | **GET** /v4/user/info | GET info
[**v4_user_profile_basic_id_get**](DefaultApi.md#v4_user_profile_basic_id_get) | **GET** /v4/user/profile/basic/{id} | GET basic by id
[**v4_user_settings_get**](DefaultApi.md#v4_user_settings_get) | **GET** /v4/user/settings | GET settings
[**v4_user_subscriptions_management_get**](DefaultApi.md#v4_user_subscriptions_management_get) | **GET** /v4/user/subscriptions/management | GET management
[**v4_vm_reset_post**](DefaultApi.md#v4_vm_reset_post) | **POST** /v4/vm/reset | POST reset
[**v4_vm_spawn_post**](DefaultApi.md#v4_vm_spawn_post) | **POST** /v4/vm/spawn | POST spawn
[**v4_vm_terminate_post**](DefaultApi.md#v4_vm_terminate_post) | **POST** /v4/vm/terminate | POST terminate
[**v5_connections_get**](DefaultApi.md#v5_connections_get) | **GET** /v5/connections | GET connections
[**v5_machine_own_post**](DefaultApi.md#v5_machine_own_post) | **POST** /v5/machine/own | POST own
[**v5_machines_get**](DefaultApi.md#v5_machines_get) | **GET** /v5/machines | GET machines
[**v5_subscriptions_pricing_get**](DefaultApi.md#v5_subscriptions_pricing_get) | **GET** /v5/subscriptions/pricing | GET pricing
[**v5_user_dashboard_inprogress_get**](DefaultApi.md#v5_user_dashboard_inprogress_get) | **GET** /v5/user/dashboard/inprogress | GET inprogress
[**v5_user_dashboard_recommended_get**](DefaultApi.md#v5_user_dashboard_recommended_get) | **GET** /v5/user/dashboard/recommended | GET recommended



## v4_access_ovpnfile_id_id1_get

> v4_access_ovpnfile_id_id1_get(id, id1)
GET ovpnfile by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**id1** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_access_ovpnfile_id_id1_id2_get

> v4_access_ovpnfile_id_id1_id2_get(id, id1, id2)
GET ovpnfile by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**id1** | **String** |  | [required] |
**id2** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_categories_list_get

> models::V4ChallengeCategoriesListGet200Response v4_challenge_categories_list_get()
GET list

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4ChallengeCategoriesListGet200Response**](_v4_challenge_categories_list_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_download_id_get

> v4_challenge_download_id_get(id, auth_user_id, expires, signature)
GET download by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**auth_user_id** | Option<**f64**> |  |  |
**expires** | Option<**f64**> |  |  |
**signature** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_id_writeup_get

> models::V4ChallengeIdWriteupGet200Response v4_challenge_id_writeup_get(id)
GET writeup by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ChallengeIdWriteupGet200Response**](_v4_challenge__id__writeup_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_info_id_get

> models::V4ChallengeInfoIdGet200Response v4_challenge_info_id_get(id)
GET info by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ChallengeInfoIdGet200Response**](_v4_challenge_info__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_own_post

> v4_challenge_own_post(v4_challenge_own_post_request)
POST own

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_challenge_own_post_request** | Option<[**V4ChallengeOwnPostRequest**](V4ChallengeOwnPostRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenge_recommended_get

> models::V4ChallengeRecommendedGet200Response v4_challenge_recommended_get()
GET recommended

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4ChallengeRecommendedGet200Response**](_v4_challenge_recommended_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenges_get

> models::V4ChallengesGet200Response v4_challenges_get(per_page)
GET challenges

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**per_page** | Option<**f64**> |  |  |

### Return type

[**models::V4ChallengesGet200Response**](_v4_challenges_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_challenges_id_download_link_get

> models::V4ChallengesIdDownloadLinkGet200Response v4_challenges_id_download_link_get(id)
GET download_link by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ChallengesIdDownloadLinkGet200Response**](_v4_challenges__id__download_link_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_connection_status_get

> Vec<serde_json::Value> v4_connection_status_get()
GET status

### Parameters

This endpoint does not need any parameter.

### Return type

[**Vec<serde_json::Value>**](serde_json::Value.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_connections_servers_get

> models::V4ConnectionsServersGet200Response v4_connections_servers_get(product)
GET servers

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product** | Option<**String**> |  |  |

### Return type

[**models::V4ConnectionsServersGet200Response**](_v4_connections_servers_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_connections_servers_switch_id_post

> models::V4ConnectionsServersSwitchIdPost200Response v4_connections_servers_switch_id_post(id, v4_connections_servers_switch_id_post_request)
POST switch by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**v4_connections_servers_switch_id_post_request** | Option<[**V4ConnectionsServersSwitchIdPostRequest**](V4ConnectionsServersSwitchIdPostRequest.md)> |  |  |

### Return type

[**models::V4ConnectionsServersSwitchIdPost200Response**](_v4_connections_servers_switch__id__post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_container_start_post

> models::V4ContainerStartPost200Response v4_container_start_post(v4_container_start_post_request)
POST start

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_container_start_post_request** | Option<[**V4ContainerStartPostRequest**](V4ContainerStartPostRequest.md)> |  |  |

### Return type

[**models::V4ContainerStartPost200Response**](_v4_container_start_post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_container_stop_post

> models::V4PwnboxStatusGet200Response v4_container_stop_post(v4_container_start_post_request)
POST stop

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_container_start_post_request** | Option<[**V4ContainerStartPostRequest**](V4ContainerStartPostRequest.md)> |  |  |

### Return type

[**models::V4PwnboxStatusGet200Response**](_v4_pwnbox_status_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_home_banners_get

> models::V4HomeBannersGet200Response v4_home_banners_get()
GET banners

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4HomeBannersGet200Response**](_v4_home_banners_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_active_get

> models::V4MachineActiveGet200Response v4_machine_active_get()
GET active

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4MachineActiveGet200Response**](_v4_machine_active_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_graph_matrix_id_get

> models::V4MachineGraphMatrixIdGet200Response v4_machine_graph_matrix_id_get(id)
GET matrix by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4MachineGraphMatrixIdGet200Response**](_v4_machine_graph_matrix__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_profile_id_get

> models::V4MachineProfileIdGet200Response v4_machine_profile_id_get(id)
GET profile by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4MachineProfileIdGet200Response**](_v4_machine_profile__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_recommended_get

> models::V4MachineRecommendedGet200Response v4_machine_recommended_get()
GET recommended

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4MachineRecommendedGet200Response**](_v4_machine_recommended_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_walkthroughs_id_get

> models::V4MachineWalkthroughsIdGet200Response v4_machine_walkthroughs_id_get(id)
GET walkthroughs by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4MachineWalkthroughsIdGet200Response**](_v4_machine_walkthroughs__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machine_walkthroughs_language_list_get

> models::V4MachineWalkthroughsLanguageListGet200Response v4_machine_walkthroughs_language_list_get()
GET list

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4MachineWalkthroughsLanguageListGet200Response**](_v4_machine_walkthroughs_language_list_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machines_id_adventure_get

> models::V4MachinesIdAdventureGet200Response v4_machines_id_adventure_get(id)
GET adventure by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4MachinesIdAdventureGet200Response**](_v4_machines__id__adventure_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_machines_id_tasks_get

> models::V4SherlocksIdTasksGet200Response v4_machines_id_tasks_get(id)
GET tasks by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SherlocksIdTasksGet200Response**](_v4_sherlocks__id__tasks_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_navigation_main_get

> models::V4NavigationMainGet200Response v4_navigation_main_get()
GET main

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4NavigationMainGet200Response**](_v4_navigation_main_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_notices_get

> models::V4NoticesGet200Response v4_notices_get()
GET notices

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4NoticesGet200Response**](_v4_notices_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_certificates_get

> models::V4ProlabCertificatesGet200Response v4_prolab_certificates_get()
GET certificates

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4ProlabCertificatesGet200Response**](_v4_prolab_certificates_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_changelogs_get

> models::V4ProlabCertificatesGet200Response v4_prolab_id_changelogs_get(id)
GET changelogs by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabCertificatesGet200Response**](_v4_prolab_certificates_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_faq_get

> models::V4ProlabIdFaqGet200Response v4_prolab_id_faq_get(id)
GET faq by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdFaqGet200Response**](_v4_prolab__id__faq_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_flags_get

> models::V4ProlabIdFlagsGet200Response v4_prolab_id_flags_get(id)
GET flags by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdFlagsGet200Response**](_v4_prolab__id__flags_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_info_get

> models::V4ProlabIdInfoGet200Response v4_prolab_id_info_get(id)
GET info by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdInfoGet200Response**](_v4_prolab__id__info_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_machines_get

> models::V4ProlabIdMachinesGet200Response v4_prolab_id_machines_get(id)
GET machines by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdMachinesGet200Response**](_v4_prolab__id__machines_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_overview_get

> models::V4ProlabIdOverviewGet200Response v4_prolab_id_overview_get(id)
GET overview by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdOverviewGet200Response**](_v4_prolab__id__overview_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_progress_get

> models::V4ProlabIdProgressGet200Response v4_prolab_id_progress_get(id)
GET progress by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdProgressGet200Response**](_v4_prolab__id__progress_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_reviews_overview_get

> models::V4ProlabIdReviewsOverviewGet200Response v4_prolab_id_reviews_overview_get(id)
GET reviews_overview by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdReviewsOverviewGet200Response**](_v4_prolab__id__reviews_overview_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolab_id_subscription_get

> models::V4ProlabIdSubscriptionGet200Response v4_prolab_id_subscription_get(id)
GET subscription by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4ProlabIdSubscriptionGet200Response**](_v4_prolab__id__subscription_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_prolabs_get

> models::V4ProlabsGet200Response v4_prolabs_get()
GET prolabs

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4ProlabsGet200Response**](_v4_prolabs_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_pwnbox_status_get

> models::V4PwnboxStatusGet200Response v4_pwnbox_status_get()
GET status

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4PwnboxStatusGet200Response**](_v4_pwnbox_status_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_pwnbox_usage_get

> models::V4PwnboxUsageGet200Response v4_pwnbox_usage_get()
GET usage

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4PwnboxUsageGet200Response**](_v4_pwnbox_usage_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_season_list_get

> models::V4SeasonListGet200Response v4_season_list_get()
GET list

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4SeasonListGet200Response**](_v4_season_list_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_season_user_rank_id_get

> models::V4SeasonUserRankIdGet200Response v4_season_user_rank_id_get(id)
GET rank by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SeasonUserRankIdGet200Response**](_v4_season_user_rank__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_categories_list_get

> models::V4SherlocksCategoriesListGet200Response v4_sherlocks_categories_list_get()
GET list

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4SherlocksCategoriesListGet200Response**](_v4_sherlocks_categories_list_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_get

> models::V4SherlocksGet200Response v4_sherlocks_get(per_page)
GET sherlocks

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**per_page** | Option<**f64**> |  |  |

### Return type

[**models::V4SherlocksGet200Response**](_v4_sherlocks_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_id_play_get

> models::V4SherlocksIdPlayGet200Response v4_sherlocks_id_play_get(id)
GET play by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SherlocksIdPlayGet200Response**](_v4_sherlocks__id__play_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_id_progress_get

> models::V4SherlocksIdProgressGet200Response v4_sherlocks_id_progress_get(id)
GET progress by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SherlocksIdProgressGet200Response**](_v4_sherlocks__id__progress_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_id_tasks_get

> models::V4SherlocksIdTasksGet200Response v4_sherlocks_id_tasks_get(id)
GET tasks by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SherlocksIdTasksGet200Response**](_v4_sherlocks__id__tasks_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_id_tasks_id1_flag_post

> v4_sherlocks_id_tasks_id1_flag_post(id, id1, v4_sherlocks_id_tasks_id1_flag_post_request)
POST flag by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**id1** | **String** |  | [required] |
**v4_sherlocks_id_tasks_id1_flag_post_request** | Option<[**V4SherlocksIdTasksId1FlagPostRequest**](V4SherlocksIdTasksId1FlagPostRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_id_writeup_get

> models::V4SherlocksIdWriteupGet200Response v4_sherlocks_id_writeup_get(id)
GET writeup by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4SherlocksIdWriteupGet200Response**](_v4_sherlocks__id__writeup_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_sherlocks_name_get

> models::V4SherlocksNameGet200Response v4_sherlocks_name_get(name)
GET sherlocks by name

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**name** | **String** |  | [required] |

### Return type

[**models::V4SherlocksNameGet200Response**](_v4_sherlocks__name__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_anonymized_id_get

> models::V4UserAnonymizedIdGet200Response v4_user_anonymized_id_get()
GET id

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4UserAnonymizedIdGet200Response**](_v4_user_anonymized_id_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_apptoken_create_post

> models::V4UserApptokenCreatePost200Response v4_user_apptoken_create_post(v4_user_apptoken_create_post_request)
POST apptoken create

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_user_apptoken_create_post_request** | Option<[**V4UserApptokenCreatePostRequest**](V4UserApptokenCreatePostRequest.md)> |  |  |

### Return type

[**models::V4UserApptokenCreatePost200Response**](_v4_user_apptoken_create_post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_apptoken_list_get

> models::V4UserApptokenListGet200Response v4_user_apptoken_list_get()
GET list

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4UserApptokenListGet200Response**](_v4_user_apptoken_list_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_info_get

> models::V4UserInfoGet200Response v4_user_info_get()
GET info

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4UserInfoGet200Response**](_v4_user_info_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_profile_basic_id_get

> models::V4UserProfileBasicIdGet200Response v4_user_profile_basic_id_get(id)
GET basic by id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::V4UserProfileBasicIdGet200Response**](_v4_user_profile_basic__id__get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_settings_get

> models::V4UserSettingsGet200Response v4_user_settings_get()
GET settings

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4UserSettingsGet200Response**](_v4_user_settings_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_user_subscriptions_management_get

> models::V4UserSubscriptionsManagementGet200Response v4_user_subscriptions_management_get()
GET management

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V4UserSubscriptionsManagementGet200Response**](_v4_user_subscriptions_management_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_vm_reset_post

> models::V4VmSpawnPost200Response v4_vm_reset_post(v4_vm_spawn_post_request)
POST reset

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_vm_spawn_post_request** | Option<[**V4VmSpawnPostRequest**](V4VmSpawnPostRequest.md)> |  |  |

### Return type

[**models::V4VmSpawnPost200Response**](_v4_vm_spawn_post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_vm_spawn_post

> models::V4VmSpawnPost200Response v4_vm_spawn_post(v4_vm_spawn_post_request)
POST spawn

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_vm_spawn_post_request** | Option<[**V4VmSpawnPostRequest**](V4VmSpawnPostRequest.md)> |  |  |

### Return type

[**models::V4VmSpawnPost200Response**](_v4_vm_spawn_post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v4_vm_terminate_post

> models::V4VmSpawnPost200Response v4_vm_terminate_post(v4_vm_spawn_post_request)
POST terminate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v4_vm_spawn_post_request** | Option<[**V4VmSpawnPostRequest**](V4VmSpawnPostRequest.md)> |  |  |

### Return type

[**models::V4VmSpawnPost200Response**](_v4_vm_spawn_post_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_connections_get

> models::V5ConnectionsGet200Response v5_connections_get()
GET connections

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V5ConnectionsGet200Response**](_v5_connections_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_machine_own_post

> v5_machine_own_post(v5_machine_own_post_request)
POST own

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**v5_machine_own_post_request** | Option<[**V5MachineOwnPostRequest**](V5MachineOwnPostRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_machines_get

> models::V5MachinesGet200Response v5_machines_get(per_page)
GET machines

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**per_page** | Option<**f64**> |  |  |

### Return type

[**models::V5MachinesGet200Response**](_v5_machines_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_subscriptions_pricing_get

> models::V5SubscriptionsPricingGet200Response v5_subscriptions_pricing_get()
GET pricing

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V5SubscriptionsPricingGet200Response**](_v5_subscriptions_pricing_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_user_dashboard_inprogress_get

> models::V5UserDashboardInprogressGet200Response v5_user_dashboard_inprogress_get()
GET inprogress

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V5UserDashboardInprogressGet200Response**](_v5_user_dashboard_inprogress_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## v5_user_dashboard_recommended_get

> models::V5UserDashboardRecommendedGet200Response v5_user_dashboard_recommended_get()
GET recommended

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::V5UserDashboardRecommendedGet200Response**](_v5_user_dashboard_recommended_get_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

