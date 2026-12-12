<?php
/**
* Plugin Name: KindSoftUA Client Lock & Clean UI
* Plugin URI:  https://kindsoftua.com
* Description: Protects client WordPress sites from accidental updates or theme/plugin changes while keeping a clean admin UI and agency attribution.
* Version:     1.0.1
* Author:      KindSoftUA WordPress White Label Team
* Author URI:  https://kindsoftua.com/wordpress-white-label.html
* License:     GPL-2.0-or-later
* License URI: https://www.gnu.org/licenses/gpl-2.0.html
* Text Domain: kindsoftua-client-lock-clean-ui
*/
if ( ! defined( 'ABSPATH' ) ) {
exit;
}
define( 'KINDCLLO_VERSION', '1.0.1' );
define( 'KINDCLLO_OPTION_KEY', 'kindcllo_settings' );
/**
* Default plugin options.
*
* @return array
*/
function kindcllo_get_default_settings() {
$current_user  = wp_get_current_user();
$default_email = ( $current_user && ! empty( $current_user->user_email ) ) ? $current_user->user_email : '';
return array(
'enabled'         => 1,
'agency_emails'   => $default_email,
'hide_notices'    => 1,
'block_file_edit' => 1,
'show_footer'     => 1,
'agency_name'     => 'KindSoftUA WordPress White Label Team',
'agency_url'      => 'https://kindsoftua.com',
);
}
/**
* Get merged plugin settings.
*
* @return array
*/
function kindcllo_get_settings() {
$saved    = get_option( KINDCLLO_OPTION_KEY, array() );
$defaults = kindcllo_get_default_settings();
if ( ! is_array( $saved ) ) {
$saved = array();
}
return wp_parse_args( $saved, $defaults );
}
/**
* Check if a user (or the current user) is an exempt agency administrator.
*
* @param int $user_id Optional user ID. Defaults to the current user.
* @return bool
*/
function kindcllo_is_exempt_user( $user_id = 0 ) {
$user_id = absint( $user_id );
if ( $user_id ) {
$user = get_userdata( $user_id );
} else {
if ( ! is_user_logged_in() ) {
return false;
}
$user = wp_get_current_user();
}
if ( ! $user || ! $user->exists() || empty( $user->user_email ) ) {
return false;
}
$settings = kindcllo_get_settings();
$raw_list = isset( $settings['agency_emails'] ) ? (string) $settings['agency_emails'] : '';
if ( '' === trim( $raw_list ) ) {
return false;
}
$user_email  = strtolower( trim( $user->user_email ) );
$user_domain = substr( strrchr( $user_email, '@' ), 1 );
$entries     = array_filter( array_map( 'trim', explode( ',', strtolower( $raw_list ) ) ) );
foreach ( $entries as $entry ) {
$clean_domain = ltrim( $entry, '@' );
if ( strpos( $entry, '@' ) === 0 && $user_domain === $clean_domain ) {
return true;
}
if ( strpos( $entry, '@' ) === false && strpos( $entry, '.' ) !== false && $user_domain === $entry ) {
return true;
}
if ( $user_email === $entry ) {
return true;
}
}
return false;
}
/**
* Determine whether client lock restrictions apply to a user (or the current user).
*
* @param int $user_id Optional user ID. Defaults to the current user.
* @return bool
*/
function kindcllo_should_lock_user( $user_id = 0 ) {
$user_id = absint( $user_id );
if ( $user_id ) {
if ( ! user_can( $user_id, 'manage_options' ) ) {
return false;
}
} else {
if ( ! current_user_can( 'manage_options' ) ) {
return false;
}
}
$settings = kindcllo_get_settings();
if ( empty( $settings['enabled'] ) ) {
return false;
}
return ! kindcllo_is_exempt_user( $user_id );
}
/**
* Restrict theme and plugin file editing capabilities for locked client users without global constants.
*
* @param string[] $caps    Primitive capabilities required of the user.
* @param string   $cap     Capability being checked.
* @param int      $user_id The user ID.
* @param array    $args    Adds context to the capability check.
* @return string[]
*/
function kindcllo_restrict_file_editing( $caps, $cap, $user_id, $args ) {
$file_edit_caps = array( 'edit_themes', 'edit_plugins', 'edit_files' );
if ( in_array( $cap, $file_edit_caps, true ) ) {
$settings = kindcllo_get_settings();
if ( ! empty( $settings['block_file_edit'] ) && kindcllo_should_lock_user( $user_id ) ) {
$caps = array( 'do_not_allow' );
}
}
return $caps;
}
add_filter( 'map_meta_cap', 'kindcllo_restrict_file_editing', 10, 4 );
/**
* Register the settings page under Settings menu.
*/
function kindcllo_register_settings_page() {
if ( kindcllo_should_lock_user() ) {
return;
}
add_options_page(
__( 'KindSoftUA Client Lock & Clean UI', 'kindsoftua-client-lock-clean-ui' ),
__( 'KindSoftUA Client Lock & Clean UI', 'kindsoftua-client-lock-clean-ui' ),
'manage_options',
'kindsoftua-client-lock-clean-ui',
'kindcllo_render_settings_page'
);
}
add_action( 'admin_menu', 'kindcllo_register_settings_page' );
/**
* Register plugin settings.
*/
function kindcllo_register_settings() {
register_setting(
'kindcllo_settings_group',
KINDCLLO_OPTION_KEY,
array(
'type'              => 'array',
'sanitize_callback' => 'kindcllo_sanitize_settings',
'default'           => kindcllo_get_default_settings(),
)
);
}
add_action( 'admin_init', 'kindcllo_register_settings' );
/**
* Sanitize plugin settings.
*
* @param array $input Raw input values.
* @return array
*/
function kindcllo_sanitize_settings( $input ) {
$defaults = kindcllo_get_default_settings();
$output   = array();
$output['enabled']         = ! empty( $input['enabled'] ) ? 1 : 0;
$output['hide_notices']    = ! empty( $input['hide_notices'] ) ? 1 : 0;
$output['block_file_edit'] = ! empty( $input['block_file_edit'] ) ? 1 : 0;
$output['show_footer']     = ! empty( $input['show_footer'] ) ? 1 : 0;
$emails_raw = isset( $input['agency_emails'] ) ? sanitize_text_field( wp_unslash( $input['agency_emails'] ) ) : '';
$parts      = explode( ',', $emails_raw );
$valid      = array();
foreach ( $parts as $part ) {
$item = strtolower( trim( $part ) );
if ( '' === $item ) {
continue;
}
if ( is_email( $item ) ) {
$valid[] = sanitize_email( $item );
} elseif ( preg_match( '/^@?[a-z0-9.-]+\.[a-z]{2,}$/i', $item ) ) {
$valid[] = ltrim( $item, '@' ) === $item && strpos( $item, '@' ) !== 0 ? $item : '@' . ltrim( $item, '@' );
}
}
$output['agency_emails'] = ! empty( $valid ) ? implode( ', ', array_unique( $valid ) ) : $defaults['agency_emails'];
$agency_name           = isset( $input['agency_name'] ) ? sanitize_text_field( wp_unslash( $input['agency_name'] ) ) : '';
$output['agency_name'] = '' !== $agency_name ? $agency_name : $defaults['agency_name'];
$agency_url           = isset( $input['agency_url'] ) ? esc_url_raw( wp_unslash( $input['agency_url'] ) ) : '';
$output['agency_url'] = '' !== $agency_url ? $agency_url : $defaults['agency_url'];
return $output;
}
/**
* Render the settings page.
*/
function kindcllo_render_settings_page() {
if ( ! current_user_can( 'manage_options' ) ) {
return;
}
$settings = kindcllo_get_settings();
?>
<div class="wrap">
<h1><?php esc_html_e( 'KindSoftUA Client Lock & Clean UI', 'kindsoftua-client-lock-clean-ui' ); ?></h1>
<p><?php esc_html_e( 'Restrict sensitive menus and noisy admin notices for client admin accounts while preserving full access for your agency.', 'kindsoftua-client-lock-clean-ui' ); ?></p>
<form method="post" action="options.php">
<?php settings_fields( 'kindcllo_settings_group' ); ?>
<table class="form-table" role="presentation">
<tr>
<th scope="row"><?php esc_html_e( 'Client Lock Status', 'kindsoftua-client-lock-clean-ui' ); ?></th>
<td>
<label>
<input type="checkbox" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[enabled]" value="1" <?php checked( 1, $settings['enabled'] ); ?> />
<?php esc_html_e( 'Enable Client Lock for non-exempt administrators', 'kindsoftua-client-lock-clean-ui' ); ?>
</label>
</td>
</tr>
<tr>
<th scope="row">
<label for="kindcllo_agency_emails"><?php esc_html_e( 'Exempt Agency Emails / Domains', 'kindsoftua-client-lock-clean-ui' ); ?></label>
</th>
<td>
<input type="text" id="kindcllo_agency_emails" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[agency_emails]" value="<?php echo esc_attr( $settings['agency_emails'] ); ?>" class="regular-text" />
<p class="description">
<?php esc_html_e( 'Comma-separated emails or domains (e.g. dev@agency.com, @agency.com) that keep full access.', 'kindsoftua-client-lock-clean-ui' ); ?>
</p>
</td>
</tr>
<tr>
<th scope="row"><?php esc_html_e( 'Admin UI Cleanup', 'kindsoftua-client-lock-clean-ui' ); ?></th>
<td>
<label style="display:block; margin-bottom:6px;">
<input type="checkbox" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[hide_notices]" value="1" <?php checked( 1, $settings['hide_notices'] ); ?> />
<?php esc_html_e( 'Hide update nags and non-essential admin notices for locked admins', 'kindsoftua-client-lock-clean-ui' ); ?>
</label>
<label style="display:block;">
<input type="checkbox" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[block_file_edit]" value="1" <?php checked( 1, $settings['block_file_edit'] ); ?> />
<?php esc_html_e( 'Disable theme and plugin file editors for locked admins', 'kindsoftua-client-lock-clean-ui' ); ?>
</label>
</td>
</tr>
<tr>
<th scope="row"><?php esc_html_e( 'White Label Footer Credit', 'kindsoftua-client-lock-clean-ui' ); ?></th>
<td>
<label style="display:block; margin-bottom:10px;">
<input type="checkbox" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[show_footer]" value="1" <?php checked( 1, $settings['show_footer'] ); ?> />
<?php esc_html_e( 'Display agency attribution link in the admin footer', 'kindsoftua-client-lock-clean-ui' ); ?>
</label>
<p style="margin-bottom:8px;">
<label for="kindcllo_agency_name"><?php esc_html_e( 'Partner / Agency Label:', 'kindsoftua-client-lock-clean-ui' ); ?></label><br />
<input type="text" id="kindcllo_agency_name" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[agency_name]" value="<?php echo esc_attr( $settings['agency_name'] ); ?>" class="regular-text" />
</p>
<p>
<label for="kindcllo_agency_url"><?php esc_html_e( 'Partner / Agency URL:', 'kindsoftua-client-lock-clean-ui' ); ?></label><br />
<input type="url" id="kindcllo_agency_url" name="<?php echo esc_attr( KINDCLLO_OPTION_KEY ); ?>[agency_url]" value="<?php echo esc_url( $settings['agency_url'] ); ?>" class="regular-text" />
</p>
</td>
</tr>
</table>
<?php submit_button(); ?>
</form>
</div>
<?php
}
/**
* Hide sensitive admin menus and block direct URL access for locked users.
*/
function kindcllo_restrict_admin_menus() {
if ( ! kindcllo_should_lock_user() ) {
return;
}
$restricted_slugs = array(
'themes.php',
'plugins.php',
'tools.php',
'options-general.php',
);
foreach ( $restricted_slugs as $slug ) {
remove_menu_page( $slug );
}
global $pagenow;
$blocked_pages = array(
'themes.php',
'theme-install.php',
'theme-editor.php',
'plugins.php',
'plugin-install.php',
'plugin-editor.php',
'tools.php',
'import.php',
'export.php',
'site-health.php',
'options-general.php',
'update-core.php',
);
if ( in_array( $pagenow, $blocked_pages, true ) ) {
wp_die(
esc_html__( 'This section is managed by your development partner to keep your site stable.', 'kindsoftua-client-lock-clean-ui' ),
esc_html__( 'Access Restricted', 'kindsoftua-client-lock-clean-ui' ),
array( 'response' => 403 )
);
}
}
add_action( 'admin_menu', 'kindcllo_restrict_admin_menus', 999 );
/**
* Remove theme and plugin file editor submenu items for locked client users.
*/
function kindcllo_remove_file_editor_menus() {
$settings = kindcllo_get_settings();
if ( ! empty( $settings['block_file_edit'] ) && kindcllo_should_lock_user() ) {
remove_submenu_page( 'themes.php', 'theme-editor.php' );
remove_submenu_page( 'plugins.php', 'plugin-editor.php' );
}
}
add_action( 'admin_menu', 'kindcllo_remove_file_editor_menus', 999 );
/**
* Clean up admin notices and update prompts for locked users.
*/
function kindcllo_clean_admin_notices() {
if ( ! kindcllo_should_lock_user() ) {
return;
}
$settings = kindcllo_get_settings();
if ( empty( $settings['hide_notices'] ) ) {
return;
}
remove_action( 'admin_notices', 'update_nag', 3 );
remove_all_actions( 'admin_notices' );
remove_all_actions( 'all_admin_notices' );
}
add_action( 'admin_head', 'kindcllo_clean_admin_notices', 1 );
/**
* Filter admin footer text for locked users.
*
* @param string $text Existing footer text.
* @return string
*/
function kindcllo_admin_footer_text( $text ) {
if ( ! kindcllo_should_lock_user() ) {
return $text;
}
$settings = kindcllo_get_settings();
if ( empty( $settings['show_footer'] ) ) {
return '';
}
$name = esc_html( $settings['agency_name'] );
$url  = esc_url( $settings['agency_url'] );
$link = '<a href="' . $url . '" target="_blank" rel="noopener noreferrer">' . $name . '</a>';
return sprintf(
/* translators: %s: Agency name link */
esc_html__( 'Managed by %s', 'kindsoftua-client-lock-clean-ui' ),
$link
);
}
add_filter( 'admin_footer_text', 'kindcllo_admin_footer_text', 99 );