# Class members
This section contains information about the many classes in OberEngine/Minesweeper.

### RenderInitializeOptions
| Member Name    | Type | Offset |
|----------------|------|--------|
| m_hWnd         | HWND | 0x0    |
| m_RenderWidth  | int  | 0x4    |
| m_RenderHeight | int  | 0x8    |
| m_RenderDepth  | int  | 0xC    |
| m_Windowed     | int  | 0x10   |

### RenderManager
| Member Name         | Type                     | Offset |
|---------------------|--------------------------|--------|
| VTABLE              | VTABLE                   | 0x0    |
| m_Format            | D3DFORMAT                | 0x4    |
| m_BackgroundColor   | unsigned int             | 0x8    |
| m_MaxTextureWidth   | int                      | 0xC    |
| m_MaxTextureHeight  | int                      | 0x10   |
| m_bSceneDirty       | bool                     | 0x14   |
| m_CachedBackBuffer  | IDirect3DTexture9*       | 0x18   |
| m_BackBufferWidth   | int                      | 0x1C   |
| m_BackBufferHeight  | int                      | 0x20   |
| m_bClearCustom      | bool                     | 0x24   |
| m_Monitor           | HMONITOR                 | 0x28   |
| m_Materials         | Material**               | 0x2C   |
| m_InitializeOptions | RenderInitializeOptions* | 0x30   |
| m_BackBufferFormat  | D3DFORMAT                | 0x34   |
| field_38            | unk(4b)                  | 0x38   |
| m_D3DDevice         | IDirect3DDevice9*        | 0x3C   |
| m_bRenderScene      | bool                     | 0x40   |
| MaterialAlpha1      | Material*                | 0x44   |
| MaterialAlpha2      | Material*                | 0x48   |
| MaterialAdditive1   | Material*                | 0x4C   |
| field_50            | NodeBase*                | 0x50   |
| field_54            | Array<NodeBase*>         | 0x54   |
| m_BackgroundSprite  | NodeSprite*              | 0x64   |
| m_Anchor            | int                      | 0x68   |
| field_6C            | bool                     | 0x6C   |
| m_bHighDPI          | bool                     | 0x6D   |
| m_bForceFilter      | bool                     | 0x6E   |
| m_bForceRecreate    | bool                     | 0x6F   |
| m_RenderScaleX      | float                    | 0x70   |
| m_RenderScaleY      | float                    | 0x74   |
| field_78            | unk(4b)                  | 0x78   |
| m_RenderTarget      | IDirect3DSurface9*       | 0x7C   |
| m_RenderTarget2     | IDirect3DSurface9*       | 0x80   |
| m_OffscreenTarget   | IDirect3DSurface9*       | 0x84   |
| field_88            | bool                     | 0x88   |
| m_bDeviceLost       | bool                     | 0x89   |
| m_EngineState       | int                      | 0x8C   |

