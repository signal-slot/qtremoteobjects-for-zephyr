# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: BSD-3-Clause


add_subdirectory(repparser)
# The library needs QtNetwork, but not its local sockets: without them (Zephyr
# has none) it has the TCP backend only.
if(TARGET Qt::Network)
    add_subdirectory(remoteobjects)
    if(TARGET Qt::Quick)
        add_subdirectory(remoteobjectsqml)
    endif()
endif()
