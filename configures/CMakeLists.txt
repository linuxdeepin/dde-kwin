option(USE_KWIN_NO_SCALE "use deepin LD_PRELOAD kwin_no_scale" OFF) # deepin v25 don't need kwin_no_scale

if (USE_KWIN_NO_SCALE)
    configure_file(kwin_no_scale.in kwin_no_scale)
    install(PROGRAMS ${CMAKE_CURRENT_BINARY_DIR}/kwin_no_scale DESTINATION "${CMAKE_INSTALL_BINDIR}")
endif()
