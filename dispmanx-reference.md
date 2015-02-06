
<style type="text/css">
h1 { font-size:120%; }
.type,.argtype { color: green; }
td.argtype {
    padding-left: 1em;
    padding-right: 1em;
    min-width:15em;
    text-align:right;
}
.definition { font-family: courier; }
.func { margin: 3em 0; }
</style>

<ul class="index">
<li><a href="#vc_dispman_init">vc_dispman_init</li>
<li><a href="#vc_dispmanx_display_close">vc_dispmanx_display_close</li>
<li><a href="#vc_dispmanx_display_get_info">vc_dispmanx_display_get_info</li>
<li><a href="#vc_dispmanx_display_open">vc_dispmanx_display_open</li>
<li><a href="#vc_dispmanx_display_open_mode">vc_dispmanx_display_open_mode</li>
<li><a href="#vc_dispmanx_display_open_offscreen">vc_dispmanx_display_open_offscreen</li>
<li><a href="#vc_dispmanx_display_reconfigure">vc_dispmanx_display_reconfigure</li>
<li><a href="#vc_dispmanx_display_set_background">vc_dispmanx_display_set_background</li>
<li><a href="#vc_dispmanx_display_set_destination">vc_dispmanx_display_set_destination</li>
<li><a href="#vc_dispmanx_element_add">vc_dispmanx_element_add</li>
<li><a href="#vc_dispmanx_element_change_attributes">vc_dispmanx_element_change_attributes</li>
<li><a href="#vc_dispmanx_element_change_layer">vc_dispmanx_element_change_layer</li>
<li><a href="#vc_dispmanx_element_change_source">vc_dispmanx_element_change_source</li>
<li><a href="#vc_dispmanx_element_modified">vc_dispmanx_element_modified</li>
<li><a href="#vc_dispmanx_element_remove">vc_dispmanx_element_remove</li>
<li><a href="#vc_dispmanx_query_image_formats">vc_dispmanx_query_image_formats</li>
<li><a href="#vc_dispmanx_rect_set">vc_dispmanx_rect_set</li>
<li><a href="#vc_dispmanx_resource_create">vc_dispmanx_resource_create</li>
<li><a href="#vc_dispmanx_resource_delete">vc_dispmanx_resource_delete</li>
<li><a href="#vc_dispmanx_resource_get_image_handle">vc_dispmanx_resource_get_image_handle</li>
<li><a href="#vc_dispmanx_resource_read_data">vc_dispmanx_resource_read_data</li>
<li><a href="#vc_dispmanx_resource_set_palette">vc_dispmanx_resource_set_palette</li>
<li><a href="#vc_dispmanx_resource_write_data">vc_dispmanx_resource_write_data</li>
<li><a href="#vc_dispmanx_resource_write_data_handle">vc_dispmanx_resource_write_data_handle</li>
<li><a href="#vc_dispmanx_snapshot">vc_dispmanx_snapshot</li>
<li><a href="#vc_dispmanx_stop">vc_dispmanx_stop</li>
<li><a href="#vc_dispmanx_update_start">vc_dispmanx_update_start</li>
<li><a href="#vc_dispmanx_update_submit">vc_dispmanx_update_submit</li>
<li><a href="#vc_dispmanx_update_submit_sync">vc_dispmanx_update_submit_sync</li>
<li><a href="#vc_dispmanx_vsync_callback">vc_dispmanx_vsync_callback</li>
<li><a href="#vc_vchi_dispmanx_init">vc_vchi_dispmanx_init</li>
</ul>
<a name="vc_dispman_init"><div class="func">
<h1>vc_dispman_init ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispman_init</span> (
<span class="argtype">void</span>
);</div>
<p class="comment">Display manager service API Same function as above, to aid migration of code.</p>
</div>
<a name="vc_dispmanx_display_close"><div class="func">
<h1>vc_dispmanx_display_close ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_display_close</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display</td></tr>
</table>
);</div>
<p class="comment">Closes a display</p>
</div>
<a name="vc_dispmanx_display_get_info"><div class="func">
<h1>vc_dispmanx_display_get_info ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_display_get_info</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">DISPMANX_MODEINFO_T *</td><td class="argname">pinfo</td></tr>
</table>
);</div>
<p class="comment">get the width, height, frame rate and aspect ratio of the display</p>
</div>
<a name="vc_dispmanx_display_open"><div class="func">
<h1>vc_dispmanx_display_open ()</h1>
<div class="definition"><span class="type">DISPMANX_DISPLAY_HANDLE_T</span> <span class="name">vc_dispmanx_display_open</span> (
<table class="args">
<tr><td class="argtype">uint32_t</td><td class="argname">device</td></tr>
</table>
);</div>
<p class="comment">Displays Opens a display on the given device</p>
</div>
<a name="vc_dispmanx_display_open_mode"><div class="func">
<h1>vc_dispmanx_display_open_mode ()</h1>
<div class="definition"><span class="type">DISPMANX_DISPLAY_HANDLE_T</span> <span class="name">vc_dispmanx_display_open_mode</span> (
<table class="args">
<tr><td class="argtype">uint32_t</td><td class="argname">device,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">mode</td></tr>
</table>
);</div>
<p class="comment">Opens a display on the given device in the request mode</p>
</div>
<a name="vc_dispmanx_display_open_offscreen"><div class="func">
<h1>vc_dispmanx_display_open_offscreen ()</h1>
<div class="definition"><span class="type">DISPMANX_DISPLAY_HANDLE_T</span> <span class="name">vc_dispmanx_display_open_offscreen</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">dest,</td></tr>
<tr><td class="argtype">DISPMANX_TRANSFORM_T</td><td class="argname">orientation</td></tr>
</table>
);</div>
<p class="comment">Open an offscreen display</p>
</div>
<a name="vc_dispmanx_display_reconfigure"><div class="func">
<h1>vc_dispmanx_display_reconfigure ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_display_reconfigure</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">mode</td></tr>
</table>
);</div>
<p class="comment">Change the mode of a display</p>
</div>
<a name="vc_dispmanx_display_set_background"><div class="func">
<h1>vc_dispmanx_display_set_background ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_display_set_background</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">uint8_t</td><td class="argname">red,</td></tr>
<tr><td class="argtype">uint8_t</td><td class="argname">green,</td></tr>
<tr><td class="argtype">uint8_t</td><td class="argname">blue</td></tr>
</table>
);</div>
<p class="comment">Set the background colour of the display</p>
</div>
<a name="vc_dispmanx_display_set_destination"><div class="func">
<h1>vc_dispmanx_display_set_destination ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_display_set_destination</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">dest</td></tr>
</table>
);</div>
<p class="comment">Sets the desstination of the display to be the given resource</p>
</div>
<a name="vc_dispmanx_element_add"><div class="func">
<h1>vc_dispmanx_element_add ()</h1>
<div class="definition"><span class="type">DISPMANX_ELEMENT_HANDLE_T</span> <span class="name">vc_dispmanx_element_add</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">int32_t</td><td class="argname">layer,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">dest_rect,</td></tr>
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">src,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">src_rect,</td></tr>
<tr><td class="argtype">DISPMANX_PROTECTION_T</td><td class="argname">protection,</td></tr>
<tr><td class="argtype">VC_DISPMANX_ALPHA_T *</td><td class="argname">alpha,</td></tr>
<tr><td class="argtype">DISPMANX_CLAMP_T *</td><td class="argname">clamp,</td></tr>
<tr><td class="argtype">DISPMANX_TRANSFORM_T</td><td class="argname">transform</td></tr>
</table>
);</div>
<p class="comment">Add an elment to a display as part of an update</p>
</div>
<a name="vc_dispmanx_element_change_attributes"><div class="func">
<h1>vc_dispmanx_element_change_attributes ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_element_change_attributes</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_ELEMENT_HANDLE_T</td><td class="argname">element,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">change_flags,</td></tr>
<tr><td class="argtype">int32_t</td><td class="argname">layer,</td></tr>
<tr><td class="argtype">uint8_t</td><td class="argname">opacity,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">dest_rect,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">src_rect,</td></tr>
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">mask,</td></tr>
<tr><td class="argtype">DISPMANX_TRANSFORM_T</td><td class="argname">transform</td></tr>
</table>
);</div>
<p class="comment">New function added to VCHI to change attributes, set_opacity does not work there.</p>
</div>
<a name="vc_dispmanx_element_change_layer"><div class="func">
<h1>vc_dispmanx_element_change_layer ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_element_change_layer</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_ELEMENT_HANDLE_T</td><td class="argname">element,</td></tr>
<tr><td class="argtype">int32_t</td><td class="argname">layer</td></tr>
</table>
);</div>
<p class="comment">Change the layer number of a display element</p>
</div>
<a name="vc_dispmanx_element_change_source"><div class="func">
<h1>vc_dispmanx_element_change_source ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_element_change_source</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_ELEMENT_HANDLE_T</td><td class="argname">element,</td></tr>
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">src</td></tr>
</table>
);</div>
<p class="comment">Change the source image of a display element</p>
</div>
<a name="vc_dispmanx_element_modified"><div class="func">
<h1>vc_dispmanx_element_modified ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_element_modified</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_ELEMENT_HANDLE_T</td><td class="argname">element,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">rect</td></tr>
</table>
);</div>
<p class="comment">Signal that a region of the bitmap has been modified</p>
</div>
<a name="vc_dispmanx_element_remove"><div class="func">
<h1>vc_dispmanx_element_remove ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_element_remove</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_ELEMENT_HANDLE_T</td><td class="argname">element</td></tr>
</table>
);</div>
<p class="comment">Remove a display element from its display</p>
</div>
<a name="vc_dispmanx_query_image_formats"><div class="func">
<h1>vc_dispmanx_query_image_formats ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_query_image_formats</span> (
<table class="args">
<tr><td class="argtype">uint32_t *</td><td class="argname">supported_formats</td></tr>
</table>
);</div>
<p class="comment">Query the image formats supported in the VMCS build</p>
</div>
<a name="vc_dispmanx_rect_set"><div class="func">
<h1>vc_dispmanx_rect_set ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_rect_set</span> (
<table class="args">
<tr><td class="argtype">VC_RECT_T *</td><td class="argname">rect,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">x_offset,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">y_offset,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">width,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">height</td></tr>
</table>
);</div>
<p class="comment">Set the entries in the rect structure</p>
</div>
<a name="vc_dispmanx_resource_create"><div class="func">
<h1>vc_dispmanx_resource_create ()</h1>
<div class="definition"><span class="type">DISPMANX_RESOURCE_HANDLE_T</span> <span class="name">vc_dispmanx_resource_create</span> (
<table class="args">
<tr><td class="argtype">VC_IMAGE_TYPE_T</td><td class="argname">type,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">width,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">height,</td></tr>
<tr><td class="argtype">uint32_t *</td><td class="argname">native_image_handle</td></tr>
</table>
);</div>
<p class="comment">Resources Create a new resource</p>
</div>
<a name="vc_dispmanx_resource_delete"><div class="func">
<h1>vc_dispmanx_resource_delete ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_resource_delete</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">res</td></tr>
</table>
);</div>
<p class="comment">Delete a resource</p>
</div>
<a name="vc_dispmanx_resource_get_image_handle"><div class="func">
<h1>vc_dispmanx_resource_get_image_handle ()</h1>
<div class="definition"><span class="type">uint32_t</span> <span class="name">vc_dispmanx_resource_get_image_handle</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">res</td></tr>
</table>
);</div>
<p class="comment">xxx hack to get the image pointer from a resource handle, will be obsolete real soon</p>
</div>
<a name="vc_dispmanx_resource_read_data"><div class="func">
<h1>vc_dispmanx_resource_read_data ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_resource_read_data</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">handle,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">p_rect,</td></tr>
<tr><td class="argtype">void *</td><td class="argname">dst_address,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">dst_pitch</td></tr>
</table>
);</div>
<p class="comment"></p>
</div>
<a name="vc_dispmanx_resource_set_palette"><div class="func">
<h1>vc_dispmanx_resource_set_palette ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_resource_set_palette</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">handle,</td></tr>
<tr><td class="argtype">void *</td><td class="argname">src_address,</td></tr>
<tr><td class="argtype">int</td><td class="argname">offset,</td></tr>
<tr><td class="argtype">int</td><td class="argname">size</td></tr>
</table>
);</div>
<p class="comment">Set the resource palette (for VC_IMAGE_4BPP and VC_IMAGE_8BPP)</p>
</div>
<a name="vc_dispmanx_resource_write_data"><div class="func">
<h1>vc_dispmanx_resource_write_data ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_resource_write_data</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">res,</td></tr>
<tr><td class="argtype">VC_IMAGE_TYPE_T</td><td class="argname">src_type,</td></tr>
<tr><td class="argtype">int</td><td class="argname">src_pitch,</td></tr>
<tr><td class="argtype">void *</td><td class="argname">src_address,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">rect</td></tr>
</table>
);</div>
<p class="comment">Write the bitmap data to VideoCore memory</p>
</div>
<a name="vc_dispmanx_resource_write_data_handle"><div class="func">
<h1>vc_dispmanx_resource_write_data_handle ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_resource_write_data_handle</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">res,</td></tr>
<tr><td class="argtype">VC_IMAGE_TYPE_T</td><td class="argname">src_type,</td></tr>
<tr><td class="argtype">int</td><td class="argname">src_pitch,</td></tr>
<tr><td class="argtype">VCHI_MEM_HANDLE_T</td><td class="argname">handle,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">offset,</td></tr>
<tr><td class="argtype">const VC_RECT_T*</td><td class="argname">rect</td></tr>
</table>
);</div>
<p class="comment"></p>
</div>
<a name="vc_dispmanx_snapshot"><div class="func">
<h1>vc_dispmanx_snapshot ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_snapshot</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">DISPMANX_RESOURCE_HANDLE_T</td><td class="argname">snapshot_resource,</td></tr>
<tr><td class="argtype">DISPMANX_TRANSFORM_T</td><td class="argname">transform</td></tr>
</table>
);</div>
<p class="comment">Take a snapshot of a display in its current state. This call may block for a time; when it completes, the snapshot is ready. only transform=0 is supported</p>
</div>
<a name="vc_dispmanx_stop"><div class="func">
<h1>vc_dispmanx_stop ()</h1>
<div class="definition"><span class="type">void</span> <span class="name">vc_dispmanx_stop</span> (
<span class="argtype">void</span>
);</div>
<p class="comment">Stop the service from being used</p>
</div>
<a name="vc_dispmanx_update_start"><div class="func">
<h1>vc_dispmanx_update_start ()</h1>
<div class="definition"><span class="type">DISPMANX_UPDATE_HANDLE_T</span> <span class="name">vc_dispmanx_update_start</span> (
<table class="args">
<tr><td class="argtype">int32_t</td><td class="argname">priority</td></tr>
</table>
);</div>
<p class="comment">Updates Start a new update, DISPMANX_NO_HANDLE on error</p>
</div>
<a name="vc_dispmanx_update_submit"><div class="func">
<h1>vc_dispmanx_update_submit ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_update_submit</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update,</td></tr>
<tr><td class="argtype">DISPMANX_CALLBACK_FUNC_T</td><td class="argname">cb_func,</td></tr>
<tr><td class="argtype">void *</td><td class="argname">cb_arg</td></tr>
</table>
);</div>
<p class="comment">Ends an update</p>
</div>
<a name="vc_dispmanx_update_submit_sync"><div class="func">
<h1>vc_dispmanx_update_submit_sync ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_update_submit_sync</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_UPDATE_HANDLE_T</td><td class="argname">update</td></tr>
</table>
);</div>
<p class="comment">End an update and wait for it to complete</p>
</div>
<a name="vc_dispmanx_vsync_callback"><div class="func">
<h1>vc_dispmanx_vsync_callback ()</h1>
<div class="definition"><span class="type">int</span> <span class="name">vc_dispmanx_vsync_callback</span> (
<table class="args">
<tr><td class="argtype">DISPMANX_DISPLAY_HANDLE_T</td><td class="argname">display,</td></tr>
<tr><td class="argtype">DISPMANX_CALLBACK_FUNC_T</td><td class="argname">cb_func,</td></tr>
<tr><td class="argtype">void *</td><td class="argname">cb_arg</td></tr>
</table>
);</div>
<p class="comment">Start triggering callbacks synced to vsync</p>
</div>
<a name="vc_vchi_dispmanx_init"><div class="func">
<h1>vc_vchi_dispmanx_init ()</h1>
<div class="definition"><span class="type">void</span> <span class="name">vc_vchi_dispmanx_init</span> (
<table class="args">
<tr><td class="argtype">VCHI_INSTANCE_T</td><td class="argname">initialise_instance,</td></tr>
<tr><td class="argtype">VCHI_CONNECTION_T **</td><td class="argname">connections,</td></tr>
<tr><td class="argtype">uint32_t</td><td class="argname">num_connections</td></tr>
</table>
);</div>
<p class="comment">Call this instead of vc_dispman_init</p>
</div>
