plugin_c_args = ['-DHAVE_CONFIG_H -DBOOB']

cdata = configuration_data()
cdata.set_quoted('PACKAGE_VERSION', gst_version)
cdata.set_quoted('PACKAGE', 'gst-agora')
cdata.set_quoted('GST_LICENSE', 'LGPL')
cdata.set_quoted('GST_API_VERSION', api_version)
cdata.set_quoted('GST_PACKAGE_NAME', 'agora source and sink pluging')
cdata.set_quoted('GST_PACKAGE_ORIGIN', 'https://www.agora.io')
configure_file(output : 'config.h', configuration : cdata)

agora_link_args = ['-L/usr/local/lib', '-lgstagorac', '-lagora_rtc_sdk']

# agorasink
agorasink_sources = [
  'agorasink/gstagorasink.c',
  ]

x264 = dependency('x264')
swscale = dependency('libswscale')
opus = dependency('opus')
av= dependency('libavcodec')

gstagorasink = library('gstagorasink',
  agorasink_sources,
  c_args: plugin_c_args,
  dependencies : [gst_dep,x264, swscale, opus, av],
  link_args: agora_link_args,
  install : true,
  install_dir : plugins_install_dir,
)

# agorasrc
agorasrc_sources = [
  'agorasrc/gstagorasrc.c',
  ]

x264 = dependency('x264')
swscale = dependency('libswscale')
opus = dependency('opus')

gst_base_dep = dependency('gstreamer-base-1.0')

gstagorasrc = library('gstagorasrc',
  agorasrc_sources,
  c_args: plugin_c_args,
  dependencies : [gst_dep,x264, swscale, opus,av, gst_base_dep],
  link_args: agora_link_args,
  install : true,
  install_dir : plugins_install_dir,
)

# agoraio
agoraio_sources = [
  'agoraio/gstagoraio.c',
  ]

x264 = dependency('x264')
swscale = dependency('libswscale')
opus = dependency('opus')

gst_base_dep = dependency('gstreamer-base-1.0')
gst_app_dep = dependency('gstreamer-app-1.0')

gstagorio = library('gstagoraio',
  agoraio_sources,
  c_args: plugin_c_args,
  dependencies : [gst_dep,x264, swscale, opus,av,gst_base_dep, gst_app_dep],
  link_args: agora_link_args,
  install : true,
  install_dir : plugins_install_dir,
)

# agoraioudp
agoraioudp_sources = [
  'agoraioudp/gstagoraioudp.c',
  ]

x264 = dependency('x264')
swscale = dependency('libswscale')
opus = dependency('opus')
av= dependency('libavcodec')
gstagorioudp = library('gstagoraioudp',
  agoraioudp_sources,
  c_args: plugin_c_args,
  dependencies : [gst_dep,x264, swscale, opus,av, gst_base_dep, gst_app_dep],
  link_args: agora_link_args,
  install : true,
  install_dir : plugins_install_dir,
)


