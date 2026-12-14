TOP=../..

include $(TOP)/configure/CONFIG
#----------------------------------------
#  ADD MACRO DEFINITIONS AFTER THIS LINE
#=============================

# For Kate Feng's implementation of devScaler.c, which uses Till
# Straumann's basicIoOps.h to bridge any mismatch between endianness
# of Joerger scaler hardware and endianness of processor.
#USR_CFLAGS += -DHAS_IOOPS_H

#=============================
# build an ioc application

# PROD_NAME is used by ADCORE to add libraries
# DBD_PREFIX is used by ADCORE to add dbd files
PROD_NAME = xxx
DBD_PREFIX = iocxxx
PROD_IOC = $(PROD_NAME)

# Note that the order in which .dbd files and libraries are added to a list
# variable is important.  For .dbd files, things must be defined before they
# are referenced by a later .dbd file.  For libraries, things must be referenced
# before they are searched for; otherwise they won't be included.

# Custom stuff in development

##################################################################
# First, define $(DBD_NAME)_DBD and $(PROD_NAME)_LIBS from the modules
# defined in RELEASE
##################################################################
DBD_SUFFIX_cygwin32 = $(error Cygwin not supported)
DBD_SUFFIX_Darwin = Darwin
DBD_SUFFIX_Linux = Linux
DBD_SUFFIX_RTEMS = RTEMS
DBD_SUFFIX_vxWorks = VX
DBD_SUFFIX_WIN32 = Win$(if $(findstring 32, $(T_A)),32,64)
DBD_NAME = $(DBD_PREFIX)$(DBD_SUFFIX_$(OS_CLASS))

DBD  += $(DBD_NAME).dbd

ifndef ADCORE
  $(DBD_NAME)_DBD += base.dbd
endif

ifdef ADCORE
  # areaDetector provides a Makefile for things it needs and supplies
  -include $(ADCORE)/ADApp/commonDriverMakefile
endif

ifdef ADSIMDETECTOR
  $(DBD_NAME)_DBD += simDetectorSupport.dbd
  $(PROD_NAME)_LIBS := simDetector $($(PROD_NAME)_LIBS)
endif


#ifdef TDS3000
#  $(DBD_NAME)_DBD += devTDS3000.dbd
#  $(PROD_NAME)_LIBS := devTDS3000 $($(PROD_NAME)_LIBS)
#endif

#ifdef CAPUTLOG
#  $(DBD_NAME)_DBD += caPutLog.dbd
#  $(PROD_NAME)_LIBS := caPutLog $($(PROD_NAME)_LIBS)
#endif

$(DBD_NAME)_DBD += $(CAPUTRECORDER_IOC_DBDS)
$(PROD_NAME)_LIBS := $(CAPUTRECORDER_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifdef SNCSEQ
  ifeq (seq-2-1, $(findstring seq-2-1, $(SNCSEQ)))
    $(DBD_NAME)_DBD += devSequencer.dbd
    $(PROD_NAME)_LIBS := seqDev seq pv $($(PROD_NAME)_LIBS)
  else ifeq (seq-2.1, $(findstring seq-2.1, $(SNCSEQ)))
    $(DBD_NAME)_DBD += devSequencer.dbd
    $(PROD_NAME)_LIBS := seqDev seq pv $($(PROD_NAME)_LIBS)
  else
    # seq 2.2.
    $(PROD_NAME)_LIBS := seq pv $($(PROD_NAME)_LIBS)
  endif
endif

ifdef ASYN
  ifndef ADCORE
    $(DBD_NAME)_DBD += asyn.dbd
  endif
  $(DBD_NAME)_DBD += drvAsynSerialPort.dbd drvAsynIPPort.dbd devGpib.dbd
  ifneq ($(wildcard $(ASYN)/dbd/drvVxi11.dbd),)
    $(DBD_NAME)_DBD += drvVxi11.dbd
  endif
  $(PROD_NAME)_LIBS := asyn $($(PROD_NAME)_LIBS)
endif

$(DBD_NAME)_DBD += $(STD_IOC_DBDS)
$(PROD_NAME)_LIBS := $(STD_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(SCALER_IOC_DBDS)
$(PROD_NAME)_LIBS := $(SCALER_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifndef ADCORE
$(DBD_NAME)_DBD += $(CALC_IOC_DBDS)
endif
$(PROD_NAME)_LIBS := $(CALC_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifndef ADCORE
$(DBD_NAME)_DBD += $(BUSY_IOC_DBDS)
endif
$(PROD_NAME)_LIBS := $(BUSY_IOC_LIBS) $($(PROD_NAME)_LIBS)


ifndef ADCORE
$(DBD_NAME)_DBD += $(SSCAN_IOC_DBDS)
endif
# Area detector doesn't include sscanProgress, 
# we used to get it incorrectly from STD, but that's been fixed
ifdef SNCSEQ
ifdef ADCORE
$(DBD_NAME)_DBD += sscanProgressSupport.dbd
endif
endif

$(PROD_NAME)_LIBS := $(SSCAN_IOC_LIBS) $($(PROD_NAME)_LIBS)


ifndef ADCORE
$(DBD_NAME)_DBD += $(AUTOSAVE_IOC_DBDS)
endif
$(PROD_NAME)_LIBS := $(AUTOSAVE_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(OPTICS_IOC_DBDS)
$(PROD_NAME)_LIBS := $(OPTICS_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifdef MCA
  $(DBD_NAME)_DBD += mcaSupport.dbd
  $(PROD_NAME)_LIBS := mca $($(PROD_NAME)_LIBS)
endif

ifdef QUADEM
  $(DBD_NAME)_DBD += drvAHxxx.dbd drvTetrAMM.dbd
  $(PROD_NAME)_LIBS := quadEM $($(PROD_NAME)_LIBS)
endif

$(DBD_NAME)_DBD += $(IP_IOC_DBDS)
$(PROD_NAME)_LIBS := $(IP_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(LUA_IOC_DBDS)
$(PROD_NAME)_LIBS := $(LUA_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifdef MODBUS
  $(DBD_NAME)_DBD += modbusSupport.dbd
  $(PROD_NAME)_LIBS := modbus $($(PROD_NAME)_LIBS)
endif

ifdef MOTOR
  $(DBD_NAME)_DBD += motorSupport.dbd devAcsMotor.dbd devAerotech.dbd
  $(DBD_NAME)_DBD += devAttocube.dbd devFaulhaberMotor.dbd devImsMotor.dbd
  $(DBD_NAME)_DBD += devKohzuMotor.dbd devMclennanMotor.dbd devMicos.dbd
  $(DBD_NAME)_DBD += devMicroMo.dbd devNewFocus.dbd devNewport.dbd
  $(DBD_NAME)_DBD += omsAsynSupport.dbd omsAsynMAXnetSupport.dbd omsAsynMXASupport.dbd
  
  ifdef SNCSEQ
  $(DBD_NAME)_DBD += devAerotechSeq.dbd devNewportSeq.dbd
  endif
  
  $(DBD_NAME)_DBD += devOriel.dbd ParkerSupport.dbd devPIJena.dbd devPIMotor.dbd PI_GCS2Support.dbd
  $(DBD_NAME)_DBD += devSPiiPlus.dbd devSmartMotorMotor.dbd devSoftMotor.dbd
  $(DBD_NAME)_DBD += devThorLabs.dbd HytecMotorDriver.dbd MicronixSupport.dbd 
  $(DBD_NAME)_DBD += NPointMotorSupport.dbd LC400MotorSupport.dbd 
  $(DBD_NAME)_DBD += AMCISupport.dbd motorSimSupport.dbd

  $(PROD_NAME)_LIBS := motor $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := Acs acsTech80 Aerotech AMCI Attocube Faulhaber HytecMotor Ims KohzuMotor $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := Mclennan Micos MicroMo Micronix NewFocus Newport NPointMotor Oriel omsAsyn PI PI_GCS2Support PIJena $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := Parker SmartMotor ThorLabs softMotor motorSimSupport $($(PROD_NAME)_LIBS)
endif


ifneq ($(OS_CLASS), vxWorks) 
ifdef OPCUA
  $(DBD_NAME)_DBD += opcua.dbd
  $(PROD_NAME)_LIBS := opcua $($(PROD_NAME)_LIBS)
endif

ifdef QUADEM
  $(DBD_NAME)_DBD += drvAHxxx.dbd drvTetrAMM.dbd
  $(PROD_NAME)_LIBS := quadEM $($(PROD_NAME)_LIBS)
endif

ifdef MOTOR
  $(DBD_NAME)_DBD += phytronSupport.dbd
  $(PROD_NAME)_LIBS := phytronAxisMotor $($(PROD_NAME)_LIBS)

  $(DBD_NAME)_DBD += devSmarActMCSMotor.dbd devSmarActMCS2Motor.dbd devSmarActSCUMotor.dbd
  $(PROD_NAME)_LIBS := smarActMotor $($(PROD_NAME)_LIBS)
endif

endif

ifdef STREAM
  $(DBD_NAME)_DBD += stream.dbd
  $(PROD_NAME)_LIBS := stream $($(PROD_NAME)_LIBS)
endif

ifdef DEVIOCSTATS
  $(DBD_NAME)_DBD += devIocStats.dbd iocAdmin.dbd
  $(PROD_NAME)_LIBS := devIocStats $($(PROD_NAME)_LIBS)
endif

ifndef ADCORE
$(DBD_NAME)_DBD += $(ALIVE_IOC_DBDS)
endif
$(PROD_NAME)_LIBS := $(ALIVE_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(DELAYGEN_IOC_DBDS)
$(PROD_NAME)_LIBS := $(DELAYGEN_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(VAC_IOC_DBDS)
$(PROD_NAME)_LIBS := $(VAC_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(LOVE_IOC_DBDS)
$(PROD_NAME)_LIBS := $(LOVE_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(VME_IOC_DBDS)
$(PROD_NAME)_LIBS := $(VME_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(SOFTGLUE_IOC_DBDS)
$(PROD_NAME)_LIBS := $(SOFTGLUE_IOC_LIBS) $($(PROD_NAME)_LIBS)

$(DBD_NAME)_DBD += $(YOKOGAWA_DAS_IOC_DBDS)
$(PROD_NAME)_LIBS := $(YOKOGAWA_DAS_IOC_LIBS) $($(PROD_NAME)_LIBS)

ifdef ETHERIP
  $(DBD_NAME)_DBD += ether_ip.dbd
  $(PROD_NAME)_LIBS := ether_ip $($(PROD_NAME)_LIBS)
endif

#ifdef FLY
#  $(DBD_NAME)_DBD += flySupport.dbd
#  $(PROD_NAME)_LIBS := fly $($(PROD_NAME)_LIBS)
#endif


##################################################################
ifeq ($(OS_CLASS), WIN32) 
  ifdef MEASCOMP
    $(DBD_NAME)_DBD += measCompSupport.dbd
    $(PROD_NAME)_LIBS := measComp $($(PROD_NAME)_LIBS)
    ifeq (win32-x86, $(findstring win32-x86, $(T_A)))
      $(PROD_NAME)_LIBS := cbw32 $($(PROD_NAME)_LIBS)
    else ifeq (windows-x64, $(findstring windows-x64, $(T_A)))
      $(PROD_NAME)_LIBS := cbw64 $($(PROD_NAME)_LIBS)
    endif
  endif

  ifdef MCA
    # If you have installed WinPcap (https://www.winpcap.org) and you want to build
    # Canberra network support uncomment the following lines
    $(DBD_NAME)_DBD += mcaCanberraSupport.dbd
    $(PROD_NAME)_LIBS := mcaCanberra $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_LIBS := wpcap Packet $($(PROD_NAME)_LIBS)

    $(DBD_NAME)_DBD += mcaAmptekSupport.dbd
    $(PROD_NAME)_LIBS := mcaAmptek $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_LIBS := libusb-1.0 $($(PROD_NAME)_LIBS)
  endif

  ifeq (win32-x86,$(findstring win32-x86, $(T_A)))
    ifdef DXP
      # If you want to build parallel port or USB interfaces to Saturn and/or
      # xMAP DXP, then uncomment the following lines
      $(DBD_NAME)_DBD += dxpSupport.dbd
      $(PROD_NAME)_LIBS := dxp handel $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_LIBS := PlxApi $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_SYS_LIBS += setupapi
    endif
  endif

  ifeq (windows-x64, $(findstring windows-x64, $(T_A)))
    ifdef DANTE
      $(DBD_NAME)_DBD += mcaDanteSupport.dbd
      $(PROD_NAME)_LIBS := mcaDante $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_LIBS := XGL_DPP $($(PROD_NAME)_LIBS)
    endif

    ifdef LABJACK
      $(DBD_NAME)_DBD += LabJackSupport.dbd
      $(PROD_NAME)_LIBS := LabJack LabJackM $($(PROD_NAME)_LIBS)
    endif
  endif
    
  ifdef DXPSITORO
    $(DBD_NAME)_DBD += dxpSITOROSupport.dbd
    $(PROD_NAME)_LIBS := dxpSITORO handelSITORO $($(PROD_NAME)_LIBS)
  endif
endif

##################################################################
ifeq ($(OS_CLASS), vxWorks) 
  ifdef ALLEN_BRADLEY
    $(PROD_NAME)_LIBS := allenBradley $($(PROD_NAME)_LIBS)
  endif

  ifdef MCA
    $(DBD_NAME)_DBD += SIS38XXSupport.dbd
    $(DBD_NAME)_DBD += mcaCanberraSupport.dbd
    $(PROD_NAME)_LIBS := SIS38XX $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_LIBS := mcaCanberra $($(PROD_NAME)_LIBS)
  endif

  ifdef IPUNIDIG
    $(DBD_NAME)_DBD += ipUnidigSupport.dbd
    $(PROD_NAME)_LIBS := ipUnidig $($(PROD_NAME)_LIBS)
  endif

  ifdef DAC128V
    $(DBD_NAME)_DBD += dac128VSupport.dbd
    $(PROD_NAME)_LIBS := dac128V $($(PROD_NAME)_LIBS)
  endif

  ifdef IP330
    $(DBD_NAME)_DBD += ip330Support.dbd
    $(PROD_NAME)_LIBS := ip330 $($(PROD_NAME)_LIBS)
  endif

  ifdef CAMAC
    $(DBD_NAME)_DBD += camacSupport.dbd
    $(DBD_NAME)_DBD += devCamacSupport.dbd
    $(PROD_NAME)_LIBS := camac devCamac $($(PROD_NAME)_LIBS)
  endif

  ifdef ALLEN_BRADLEY
    $(DBD_NAME)_DBD += allenBradley.dbd
  endif

  ifdef IPAC
    $(DBD_NAME)_DBD += tyGSOctal.dbd
    $(DBD_NAME)_DBD += drvIpac.dbd
    $(PROD_NAME)_LIBS := TyGSOctal Ipac $($(PROD_NAME)_LIBS)
    $(DBD_NAME)_DBD += IP520.dbd
    $(PROD_NAME)_LIBS := IP520 $($(PROD_NAME)_LIBS)
  endif

  ifdef ASYN
    $(DBD_NAME)_DBD += drvGsIP488.dbd
  endif

  ifdef MOTOR
    $(DBD_NAME)_DBD += devDeltaTau.dbd
    $(DBD_NAME)_DBD += devOms.dbd
    $(PROD_NAME)_LIBS := oms DeltaTau $($(PROD_NAME)_LIBS)
  endif

#  ifdef FLY
#    $(DBD_NAME)_DBD += flyVXSupport.dbd
#    $(PROD_NAME)_LIBS := fly $($(PROD_NAME)_LIBS)
#  endif

endif

##################################################################
ifeq ($(OS_CLASS), Linux) 
  
ifdef ADURL
  $(DBD_NAME)_DBD += URLDriverSupport.dbd
  $(PROD_NAME)_LIBS := URLDriver $($(PROD_NAME)_LIBS)
endif

ifdef ADGENICAM
  $(PROD_NAME)_LIBS := ADGenICam $($(PROD_NAME)_LIBS)
endif

ifdef ADANDOR
  $(DBD_NAME)_DBD += andorCCDSupport.dbd
  $(DBD_NAME)_DBD += shamrockSupport.dbd
  $(PROD_NAME)_LIBS := andorCCD $($(PROD_NAME)_LIBS)

  PROD_SYS_LIBS_Linux += andor
  PROD_SYS_LIBS_Linux += shamrockcif

endif

ifdef ADARAVIS
  $(DBD_NAME)_DBD += ADAravisSupport.dbd

  PROD_LIBS += ADAravis
  PROD_SYS_LIBS_Linux += ADAravis
  PROD_SYS_LIBS_Linux += ADGenICam
  PROD_SYS_LIBS_Linux += aravis-0.8
  PROD_SYS_LIBS += gio-2.0 gobject-2.0 gthread-2.0 glib-2.0
  PROD_SYS_LIBS_Linux += usb-1.0
endif

ifdef ADVIMBA
  $(DBD_NAME)_DBD += ADVimbaSupport.dbd

  PROD_LIBS += ADVimba
  PROD_SYS_LIBS_Linux += ADVimba
  PROD_SYS_LIBS_Linux += VimbaC
  PROD_SYS_LIBS_Linux += VimbaCPP
  PROD_SYS_LIBS_Linux += VimbaImageTransform
endif

ifdef ADSPINNAKER

  PROD_LIBS += ADSpinnaker
  $(DBD_NAME)_DBD += ADSpinnakerSupport.dbd
 
# We use PROD_SYS_LIBS even though varios so files are in the ADSpinnaker tree 
# because we are doing static build but the file is a .so file, not a .a file.

PROD_SYS_LIBS_Linux += Spinnaker
PROD_SYS_LIBS_Linux += GCBase_gcc540_v3_0
PROD_SYS_LIBS_Linux += GenApi_gcc540_v3_0
PROD_SYS_LIBS_Linux += NodeMapData_gcc540_v3_0
PROD_SYS_LIBS_Linux += MathParser_gcc540_v3_0
PROD_SYS_LIBS_Linux += XmlParser_gcc540_v3_0
PROD_SYS_LIBS_Linux += Log_gcc540_v3_0

endif

ifdef ADPOINTGREY
  $(DBD_NAME)_DBD += pointGreySupport.dbd
  $(PROD_NAME)_LIBS := pointGrey $($(PROD_NAME)_LIBS)
#  $(PROD_NAME)_LIBS := flycapture $($(PROD_NAME)_LIBS)

PROD_SYS_LIBS_Linux += flycapture
endif

ifdef ADPROSILICA
  $(DBD_NAME)_DBD += prosilicaSupport.dbd
  $(PROD_NAME)_LIBS := prosilica $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := PvAPI $($(PROD_NAME)_LIBS)


PROD_SYS_LIBS_Linux += prosilica 
PROD_SYS_LIBS_Linux += PvAPI
PROD_SYS_LIBS_Linux += readline

endif

ifdef ADPIXIRAD
  $(DBD_NAME)_DBD += pixiradSupport.dbd
  $(PROD_NAME)_LIBS := pixirad $($(PROD_NAME)_LIBS)
endif

ifdef ADMAR345
  $(DBD_NAME)_DBD += mar345Support.dbd
  $(PROD_NAME)_LIBS := mar345 $($(PROD_NAME)_LIBS)
endif

ifdef ADPILATUS
  $(DBD_NAME)_DBD +=  pilatusDetectorSupport.dbd
  $(PROD_NAME)_LIBS := pilatusDetector $($(PROD_NAME)_LIBS)
#  $(PROD_NAME)_LIBS := cbfad $($(PROD_NAME)_LIBS)


PROD_SYS_LIBS += cbfad
endif

ifdef ADEIGER
  $(DBD_NAME)_DBD +=  eigerDetectorSupport.dbd
  $(PROD_NAME)_LIBS := eigerDetector $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := frozen $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS := hdf5_hl $($(PROD_NAME)_LIBS)

 # PROD_SYS_LIBS  += eigerDetector
  PROD_SYS_LIBS  += frozen 
  PROD_SYS_LIBS  += hdf5_hl hdf5
  PROD_SYS_LIBS  += zmq 


ifdef ZMQ_LIB
  zmq_DIR        += $(ZMQ_LIB)
  PROD_LIBS      += zmq
else
  PROD_SYS_LIBS  += zmq
endif
endif


ifdef PVADRIVER
  $(DBD_NAME)_DBD += pvaDriverSupport.dbd
  $(PROD_NAME)_LIBS := pvaDriver $($(PROD_NAME)_LIBS)
endif
    
  ifdef DANTE
    $(DBD_NAME)_DBD += mcaDanteSupport.dbd
    $(PROD_NAME)_LIBS := mcaDante $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_SYS_LIBS += XGL_DPP
  endif
    
  ifdef DXP
    # If your host supports parallel port or USB interfaces to Saturn DXP, set
    # LINUX_USB_INSTALLED to YES in <synApps>/configure/CONFIG_SITE.
    ifeq ($(LINUX_USB_INSTALLED), YES)
      $(DBD_NAME)_DBD += dxpSupport.dbd
      $(PROD_NAME)_LIBS  := dxp handel $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_SYS_LIBS += usb 
    endif
  endif

  ifdef MCA
    # If your host supports libpcap and libnet and you want to build Canberra network
    # support, set LINUX_NET_INSTALLED to YES in <synApps>/configure/CONFIG_SITE.
    ifeq ($(LINUX_NET_INSTALLED), YES)
      $(DBD_NAME)_DBD += mcaCanberraSupport.dbd
      $(PROD_NAME)_LIBS := mcaCanberra $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_SYS_LIBS += net pcap
    endif

    # If your host supports libusb-1.0 and you want to build Amptek
    # support, set LINUX_USB-1.0_INSTALLED to YES in <synApps>/configure/CONFIG_SITE.
    ifeq ($(LINUX_USB-1.0_INSTALLED), YES)
      $(DBD_NAME)_DBD += mcaAmptekSupport.dbd
      $(PROD_NAME)_LIBS := mcaAmptek $($(PROD_NAME)_LIBS)
      $(PROD_NAME)_SYS_LIBS += usb-1.0
    endif
  endif

  ifdef IPAC
    $(DBD_NAME)_DBD += drvIpac.dbd
    $(PROD_NAME)_LIBS := Ipac $($(PROD_NAME)_LIBS)
  endif

  ifdef IPUNIDIG
    $(DBD_NAME)_DBD += ipUnidigSupport.dbd
    $(PROD_NAME)_LIBS := ipUnidig $($(PROD_NAME)_LIBS)
  endif

  ifdef DAC128V
    $(DBD_NAME)_DBD += dac128VSupport.dbd
    $(PROD_NAME)_LIBS := dac128V $($(PROD_NAME)_LIBS)
  endif

  ifdef IP330
    $(DBD_NAME)_DBD += ip330Support.dbd
    $(PROD_NAME)_LIBS := ip330 $($(PROD_NAME)_LIBS)
  endif

ifeq (linux-arm, $(findstring linux-arm, $(T_A)))
  ifdef SOFTGLUEZYNQ
    $(DBD_NAME)_DBD += softGlueZynqSupport.dbd
    $(PROD_NAME)_LIBS := softGlueZynq $($(PROD_NAME)_LIBS)
  endif
endif

  ifdef GALIL
    $(DBD_NAME)_DBD += GalilSupport.dbd
    $(PROD_NAME)_LIBS := GalilSupport $($(PROD_NAME)_LIBS)
  endif
    
  ifdef XSPRESS3
    $(DBD_NAME)_DBD += xspress3Support.dbd
    $(PROD_NAME)_LIBS := xspress3Epics xspress3 img_mod $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_SYS_LIBS += pthread rt
    
  endif

  ifdef KETEK
    $(DBD_NAME)_DBD += ketekSupport.dbd
    $(PROD_NAME)_LIBS := ketek $($(PROD_NAME)_LIBS)
  endif
    
  ifdef LABJACK
    $(DBD_NAME)_DBD += LabJackSupport.dbd
    $(PROD_NAME)_LIBS := LabJack $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_SYS_LIBS += LabJackM
  endif

  ifdef MCOREUTILS
    $(DBD_NAME)_DBD += mcoreutils.dbd
    $(PROD_NAME)_LIBS := mcoreutils $($(PROD_NAME)_LIBS)
  endif

  ifdef MEASCOMP
  ifdef ULDAQ
    uldaq_DIR = $(ULDAQ)/lib

    $(DBD_NAME)_DBD += measCompSupport.dbd
    $(PROD_NAME)_LIBS := uldaq $($(PROD_NAME)_LIBS)
    $(PROD_NAME)_LIBS := measComp $($(PROD_NAME)_LIBS)
  endif
  endif

  ifdef MOTOR
    $(DBD_NAME)_DBD += AcsMotionSupport.dbd
    $(PROD_NAME)_LIBS := AcsMotion $($(PROD_NAME)_LIBS)
  endif

  ifdef PYDEVSUP
    PY_LD_VER = 3.9
    $(DBD_NAME)_DBD += pyDevSup.dbd
    $(PROD_NAME)_LIBS := pyDevSup$(PY_LD_VER) $($(PROD_NAME)_LIBS)
  endif

  ifdef URROBOT
    $(DBD_NAME)_DBD += urRobotSupport.dbd
    $(PROD_NAME)_LIBS := urRobot rtde $($(PROD_NAME)_LIBS)
  endif

  ifeq ($(TIRPC), YES)
    $(PROD_NAME)_SYS_LIBS += tirpc
  endif   
endif


# pvAccess server
ifdef EPICS_QSRV_MAJOR_VERSION
  $(DBD_NAME)_DBD += qsrv.dbd
  $(DBD_NAME)_DBD += PVAServerRegister.dbd
  $(PROD_NAME)_LIBS := qsrv $($(PROD_NAME)_LIBS)
  $(PROD_NAME)_LIBS += $(EPICS_BASE_PVA_CORE_LIBS)
endif

$(PROD_NAME)_LIBS += $(EPICS_BASE_IOC_LIBS)

# <name>_registerRecordDeviceDriver.cpp will be created from <name>.dbd
ifeq ($(OS_CLASS), vxWorks) 
  $(PROD_NAME)_SRCS  += $(DBD_NAME)_registerRecordDeviceDriver.cpp
else
  $(PROD_NAME)_SRCS  += $(DBD_NAME)_registerRecordDeviceDriver.cpp $(PROD_NAME)Main.cpp
endif

#The following adds support from base/src/vxWorks
$(PROD_NAME)_OBJS_vxWorks += $(EPICS_BASE_BIN)/vxComLibrary

# Here's how to print out all gnumake variables
#$(foreach v, $(.VARIABLES), $(info $(v) = $($(v))))
# print out just one variable
#$(info SUPPORT = $(SUPPORT))

SCRIPTS += GenLuaModules.pl

# Need to go up a directory because LIB_INSTALLS evaluates in O.<arch> folder
LIB_INSTALLS += ../settings.lua

#===========================

include $(TOP)/configure/RULES
#----------------------------------------
#  ADD RULES AFTER THIS LINE
