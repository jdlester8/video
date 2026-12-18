set(examples_as_tests_sources)
if(${ENABLE_EXAMPLES})
    set(examples_as_tests_sources
        #test/video-examples-test-suite.cc
        )
endif()

build_lib(
    LIBNAME video
    SOURCE_FILES model/video.cc
                 helper/video-helper.cc
    HEADER_FILES model/video.h
                 helper/video-helper.h
    LIBRARIES_TO_LINK ${libcore}
    TEST_SOURCES test/video-test-suite.cc
                 ${examples_as_tests_sources}
)
