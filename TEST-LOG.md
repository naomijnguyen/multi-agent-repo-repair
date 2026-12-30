# Test log

> Protects the repaired notes app from storage to screen.

**Latest result: Passed** · December 30, 2026 · version `4721c01`

| Suite | What it checks | Result | Passed | Failed | Skipped | Time |
|---|---|---|---|---|---|---|
| Project check | Notes, imports, exports, the web server and browser state. | Passed | 112 | 0 | 0 | 26.9s |

## Not covered yet

- The separate check in a real Chrome browser is not part of this log.

## Every test

<details><summary>Project check (112)</summary>

`./scripts/check.sh`

- Passed: only the newest read generation may publish
- Passed: a completed save clears only fields that still contain the submitted draft
- Passed: test_cors_origin_is_limited_to_local_ui (ApiTests)
- Passed: test_create_and_list (ApiTests)
- Passed: test_create_deduplicates_equivalent_normalized_tags (ApiTests)
- Passed: test_create_rejects_invalid_field_types (ApiTests)
- Passed: test_create_rejects_malformed_json (ApiTests)
- Passed: test_create_rejects_non_object_json (ApiTests)
- Passed: test_delete_existing_note (ApiTests)
- Passed: test_delete_rejects_invalid_ids_and_extra_segments (ApiTests)
- Passed: test_empty_import_returns_200_without_mutation (ApiTests)
- Passed: test_error_shape (ApiTests)
- Passed: test_export_returns_portable_public_note_document (ApiTests)
- Passed: test_import_creates_one_ordered_batch_with_local_ids (ApiTests)
- Passed: test_import_invalid_timestamp_causes_zero_mutation (ApiTests)
- Passed: test_import_storage_value_error_escapes_as_server_failure (ApiTests)
- Passed: test_known_route_with_wrong_method_returns_405 (ApiTests)
- Passed: test_search_uses_camel_case_timestamp (ApiTests)
- Passed: test_default_data_path_names_a_sqlite_database (CompositionTests)
- Passed: test_invalid_database_fails_without_memory_fallback (CompositionTests)
- Passed: test_invalid_port_fails_before_creating_database (CompositionTests)
- Passed: test_repository_uses_canonical_configured_data_path (CompositionTests)
- Passed: test_server_closes_repository_when_binding_fails (CompositionTests)
- Passed: test_server_uses_sqlite_and_supports_ephemeral_port (CompositionTests)
- Passed: test_service_and_repository_share_the_same_state_owner (CompositionTests)
- Passed: test_existing_export_is_unchanged_without_explicit_replace (ExportConnectionTests)
- Passed: test_real_export_recovers_notes_into_a_separate_database_and_restart (ExportConnectionTests)
- Passed: test_client_fetches_one_complete_export_document (ExportToolTests)
- Passed: test_client_rejects_malformed_success_response (ExportToolTests)
- Passed: test_export_notes_publishes_only_after_valid_response (ExportToolTests)
- Passed: test_default_publication_wins_no_overwrite_race (ExporterTests)
- Passed: test_empty_export_is_a_valid_document (ExporterTests)
- Passed: test_failed_replace_preserves_previous_bytes_and_cleans_temporary_file (ExporterTests)
- Passed: test_writes_readable_utf8_json_without_replacing_existing_files (ExporterTests)
- Passed: test_disallowed_origin_cannot_delete (HttpBoundaryTests)
- Passed: test_foreign_and_opaque_origins_cannot_mutate_state (HttpBoundaryTests)
- Passed: test_oversized_json_body_is_rejected_before_mutation (HttpBoundaryTests)
- Passed: test_preflight_and_unsupported_methods_use_json_contract (HttpBoundaryTests)
- Passed: test_same_origin_json_mutation_succeeds (HttpBoundaryTests)
- Passed: test_wrong_or_missing_json_media_type_cannot_mutate_state (HttpBoundaryTests)
- Passed: test_corrupt_configured_database_prevents_server_startup (HttpPersistenceTests)
- Passed: test_create_and_delete_survive_real_process_restarts (HttpPersistenceTests)
- Passed: test_incompatible_configured_database_prevents_server_startup (HttpPersistenceTests)
- Passed: test_one_process_serves_ui_assets_and_api (HttpPersistenceTests)
- Passed: test_cli_batch_is_visible_and_survives_process_restart (ImportConnectionTests)
- Passed: test_empty_import_is_no_op_and_does_not_consume_id (ImportConnectionTests)
- Passed: test_later_invalid_timestamp_rejects_complete_import (ImportConnectionTests)
- Passed: test_mid_batch_storage_failure_rolls_back_and_retry_is_clean (ImportConnectionTests)
- Passed: test_api_error_preserves_useful_message_without_retry (ImportToolTests)
- Passed: test_client_posts_one_complete_payload_to_batch_route (ImportToolTests)
- Passed: test_connection_error_names_the_api_origin (ImportToolTests)
- Passed: test_empty_batch_response_is_accepted (ImportToolTests)
- Passed: test_invalid_success_response_is_not_reported_as_success (ImportToolTests)
- Passed: test_malformed_import_file_has_a_useful_error (ImportToolTests)
- Passed: test_read_import_payload_preserves_original_fields (ImportToolTests)
- Passed: test_empty_payload_validates_to_empty_draft_list (ImportTests)
- Passed: test_file_import_delegates_to_one_batch_operation (ImportTests)
- Passed: test_import_deduplicates_normalized_tags_in_first_seen_order (ImportTests)
- Passed: test_imports_notes (ImportTests)
- Passed: test_invalid_note_does_not_partially_import (ImportTests)
- Passed: test_invalid_timestamp_anywhere_rejects_entire_payload (ImportTests)
- Passed: test_legacy_adapter_accepts_old_and_current_timestamp_keys (ImportTests)
- Passed: test_legacy_normalizer_uses_canonical_rules (ImportTests)
- Passed: test_missing_timestamp_is_assigned_in_utc (ImportTests)
- Passed: test_requires_notes_list (ImportTests)
- Passed: test_validates_typed_drafts_in_input_order_and_ignores_source_ids (ImportTests)
- Passed: test_add_copies_tags (RepositoryTests)
- Passed: test_concurrent_adds_assign_unique_sequential_ids (RepositoryTests)
- Passed: test_data_file_keeps_legacy_environment_name_compatible (RepositoryTests)
- Passed: test_data_file_prefers_canonical_environment_name (RepositoryTests)
- Passed: test_delete_existing_note (RepositoryTests)
- Passed: test_ids_increment (RepositoryTests)
- Passed: test_list_copies_note_tags (RepositoryTests)
- Passed: test_list_returns_copy (RepositoryTests)
- Passed: test_note_serializes_with_api_timestamp_name (RepositoryTests)
- Passed: test_blank_search_returns_all_notes (ServiceTests)
- Passed: test_blank_title_fails (ServiceTests)
- Passed: test_create_deduplicates_normalized_tags_in_first_seen_order (ServiceTests)
- Passed: test_create_normalizes_each_tag_once (ServiceTests)
- Passed: test_create_normalizes_tags (ServiceTests)
- Passed: test_create_rejects_malformed_fields (ServiceTests)
- Passed: test_create_trims_fields_and_omits_empty_tags (ServiceTests)
- Passed: test_delete_delegates_to_repository (ServiceTests)
- Passed: test_delete_rejects_non_positive_or_non_integer_ids (ServiceTests)
- Passed: test_empty_import_does_not_call_storage (ServiceTests)
- Passed: test_import_validates_then_delegates_once_to_batch_operation (ServiceTests)
- Passed: test_invalid_import_never_calls_storage (ServiceTests)
- Passed: test_search_matches_body (ServiceTests)
- Passed: test_search_matches_normalized_title_and_tag (ServiceTests)
- Passed: test_add_list_delete_and_clear (MemoryRepositoryConformanceTests)
- Passed: test_add_many_preserves_order_assigns_local_ids_and_timestamps (MemoryRepositoryConformanceTests)
- Passed: test_empty_add_many_does_not_consume_an_id (MemoryRepositoryConformanceTests)
- Passed: test_returned_notes_do_not_mutate_storage (MemoryRepositoryConformanceTests)
- Passed: test_single_add_cannot_interleave_inside_batch_ids (MemoryRepositoryConformanceTests)
- Passed: test_add_list_delete_and_clear (SQLiteRepositoryTests)
- Passed: test_add_many_preserves_order_assigns_local_ids_and_timestamps (SQLiteRepositoryTests)
- Passed: test_committed_delete_survives_close_and_reopen (SQLiteRepositoryTests)
- Passed: test_committed_note_survives_close_and_reopen (SQLiteRepositoryTests)
- Passed: test_concurrent_adds_assign_unique_sequential_ids (SQLiteRepositoryTests)
- Passed: test_empty_add_many_does_not_consume_an_id (SQLiteRepositoryTests)
- Passed: test_failed_batch_rolls_back_preserves_existing_and_retries_cleanly (SQLiteRepositoryTests)
- Passed: test_failed_write_rolls_back_and_connection_remains_usable (SQLiteRepositoryTests)
- Passed: test_invalid_database_fails_visibly (SQLiteRepositoryTests)
- Passed: test_returned_notes_do_not_mutate_storage (SQLiteRepositoryTests)
- Passed: test_schema_version_is_recorded (SQLiteRepositoryTests)
- Passed: test_single_add_cannot_interleave_inside_batch_ids (SQLiteRepositoryTests)
- Passed: test_unknown_schema_version_fails_visibly (SQLiteRepositoryTests)
- Passed: test_unversioned_compatible_notes_table_is_adopted_without_data_loss (SQLiteRepositoryTests)
- Passed: test_unversioned_compatible_table_with_unreadable_rows_is_not_adopted (SQLiteRepositoryTests)
- Passed: test_unversioned_database_with_unrelated_table_is_not_modified (SQLiteRepositoryTests)
- Passed: test_unversioned_incompatible_notes_table_is_not_modified (SQLiteRepositoryTests)
- Passed: test_version_one_database_missing_notes_table_is_not_modified (SQLiteRepositoryTests)

</details>

## History

| Date | Version | Result | Passed | Failed | Skipped |
|---|---|---|---|---|---|
| 2026-12-30 10:29 | `4721c01` | Passed | 112 | 0 | 0 |
